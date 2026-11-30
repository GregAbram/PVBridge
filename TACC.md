# ParaView on a TACC compute node

How to run the ParaView side of the system on a TACC compute node (written for
Lonestar6), while the apps, the headset and the voice service stay at home.
This setup was used for the first time on 2026-11-24 and worked from start to
finish. For the whole system, see `OVERVIEW.md` in the DataManager repository;
for the voice service, `voice/README.md`.

## The layout

```
 TACC compute node                         home (laptop + lab PC + headset)
 +-----------------------------+
 | ParaView GUI (DCV session)  |  ssh tunnel through the login node,
 |  + DMLink  -> dm (root)     |  started from the laptop:
 |  + pvbridge :9020           |    laptop:9120 -> node:9020  (pvbridge)
 | dm --store $WORK/dmstore    |    laptop:9010 -> node:9010  (dm)
 |    on 127.0.0.1:9010        |
 | pvbatch bake.py (bakes)     |  laptop: voice service (nli_server.py)
 +-----------------------------+  lab PC: dm cache, --upstream laptop:9010
                                  Quest / Unity apps: the lab PC's dm
```

- **The root dm runs on the node**, next to ParaView, with its store on
  `$WORK`, so the store and its identity (`.dm-id`) outlive the job. ParaView's
  DMLink writes to it locally, and bakes run there at full speed.
- **Both connections start from home**, through one ssh tunnel: compute nodes
  can't be reached from outside TACC, and they don't connect out to home.
- **The lab PC's dm is a cache** of the node's dm, reached through the tunnel
  on the laptop. Apps and the headset use the lab PC's dm, as they always do.

## Once: build and install on ls6

On a login node, in `$WORK`:

1. **The DataManager.** The repository is private, so clone it with an ssh key
   that GitHub knows. If there isn't one on ls6, make a git bundle at home and
   copy it over:
   ```bash
   git bundle create dm.bundle main            # at home
   git clone dm.bundle DataManager             # on ls6
   ```
   Build it with gcc 13 and a static C++ runtime. With the system compiler,
   CMake picks an old `c++`, and `std::filesystem` fails to link.
   ```bash
   cd $WORK/DataManager
   GCC=/scratch/tacc/apps/gcc/13.2.0/bin
   CC=$GCC/gcc CXX=$GCC/g++ cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
     -DCMAKE_EXE_LINKER_FLAGS="-static-libstdc++ -static-libgcc" \
     -DCMAKE_SHARED_LINKER_FLAGS="-static-libstdc++ -static-libgcc"
   cmake --build build -j 8 && (cd build && ctest)
   mkdir -m 700 $WORK/dmstore
   ```
2. **pvbridge and the voice helpers.** Clone PVBridge into `$WORK/pvbridge`.
   The node needs `pvbridge.py`, `voice/bake.py` and `voice/pvlink.py`.
   Make `$WORK/pvbridge/visualizations` for saved states and bake logs.
3. **ParaView plugins** the prompt uses, such as PVPlugins'
   `MolarPointSampler.py`, in `$WORK/ParaViewPlugins`.
4. **pvbridge's token:** `~/.pvbridge/keys.env` (mode 600) in the ls6 home,
   with only the `PVBRIDGE_TOKEN=...` line from the laptop's `keys.env`. The
   language-model keys stay at home.
5. **The voice service's config:** a JSON like `voice/remote-ls6.json`, with
   your own paths on ls6. It names the DMLink plugin, plugins to load, the data
   folders the model may open (`data_roots`), and the paths of `pvbatch`,
   `bake.py`, `dm_probe` and the folder for saved states (`vis_dir`). Keep
   `data_roots` narrow: searching all of `$WORK` makes "open a file" slow.

ParaView 6.1.1 is at `/opt/apps/intel24/paraview/6.1.1/bin`. `module load`
doesn't work in a non-login ssh command, so use full paths there.

## Each session

1. **Open the ssh master to ls6** on the laptop (this asks for MFA once):
   ```bash
   ssh -fN ls6
   ```
   This needs `ControlMaster auto`, a `ControlPath` and `ControlPersist` in
   the `Host ls6` entry of `~/.ssh/config`. Later connections, including ones
   to compute nodes through it, then need no MFA.
2. **Get a compute node** with a DCV desktop (TACC Analysis Portal or a DCV
   job), and note its name, such as `c311-011`. For batch jobs, use the
   `normal` queue: `development` allows one job per user.
3. **On the node, start the root dm:**
   ```bash
   nohup $WORK/DataManager/build/dm --store $WORK/dmstore --host 127.0.0.1 \
     --no-discovery > $WORK/dm-node.log 2>&1 &
   ```
4. **In ParaView on the node** (the DCV desktop), load DMLink (Plugin Manager,
   Auto Load). Then start pvbridge from the Python Shell:
   ```python
   import importlib.util, sys; _spec = importlib.util.spec_from_file_location("pvbridge", "/work/<…>/pvbridge/pvbridge.py"); pvbridge = importlib.util.module_from_spec(_spec); sys.modules["pvbridge"] = pvbridge; _spec.loader.exec_module(pvbridge); pvbridge.start()
   ```
5. **On the laptop, the tunnel** (leave it running in a terminal):
   ```bash
   ssh -N -o ServerAliveInterval=30 -o ExitOnForwardFailure=yes \
     -o StrictHostKeyChecking=accept-new -J ls6 \
     -L 9120:127.0.0.1:9020 -L 0.0.0.0:9010:127.0.0.1:9010 <node>
   ```
   - pvbridge comes to the laptop's port 9120, because a ParaView running on
     the laptop may already hold 9020.
   - The dm comes to the laptop's port 9010 on all interfaces, so the lab PC
     can reach it. Allow incoming 9010 in the laptop's firewall.
6. **On the lab PC, a cache of the node's dm:**
   ```bash
   dm --store <a cache store> --upstream <laptop address>:9010
   ```
   Use a store kept for this cache, not the lab PC's own root store.
7. **On the laptop, the voice service:**
   ```bash
   PVBRIDGE_URL=http://127.0.0.1:9120 ~/pvbridge/voice/nli_server.py \
     -m sn-gptoss120 --dm 127.0.0.1:9010 --config <your remote-ls6.json>
   ```
   `--dm` is the dm as the node sees it. The config makes the helpers use the
   node's paths.

Then talk to ParaView from the headset (hold X) or `talk.py --server`, and the
geometry reaches the apps through the node's dm and the lab PC's cache.

## Bakes on the node

"Bake it as <name>" saves the ParaView state on the node and runs `pvbatch
bake.py` there in the background. It writes each time step to the node's dm,
as project `GDA/<name>` and state `GDA-<name>` in `$WORK/dmstore`. The log is
`$WORK/pvbridge/visualizations/<name>.bake.log`. The first bake on the node
wrote 41 time steps of five objects (288 MB) in 21 seconds.

**Bringing a bake home.** A cache keeps only the time steps an app has shown,
and when the job ends the node's dm is gone. To keep a bake, copy it into a
root store at home:

```bash
ssh ls6 'cd $WORK/dmstore && tar czf - GDA/<name> .states/GDA-<name>.json' > bake.tgz
```

Unpack it into the store of a root dm at home, with that dm stopped. Then
start it as a root (no `--upstream`). The headset's cache records which root
it came from, so the store the Quest already caches is a good choice. Apps
pick the state from the thumbstick, or set it as current first with
`.states/current`.

## When the job ends

Everything on the node stops: ParaView, pvbridge and the node's dm. The tunnel
drops, and the lab PC's cache has no upstream. Data in `$WORK/dmstore` stays.
For the next session, get a node and repeat the session steps. Steps 3 and 4
are on the new node, and the tunnel and voice service use its name.

## Known issues

- **A headset caching a cache.** With the lab PC as a cache of the node's root,
  PVAR on the Quest linked but stored nothing new, while Unity on the lab PC
  got the data. A likely cause: the Quest's cache had been made from a
  different root. Serving the bake from a home root that the Quest's cache
  belongs to worked. Not yet resolved.
- **The node's dm logged a resend loop** ("client 127.0.0.1 dropped 1
  item(s)", about 10 a second) for an item it couldn't read. Fixed in
  DataManager `5621e8b`; rebuild on ls6 to pick it up.
- **pvbridge needs the GUI.** A headless mode, so a batch job can run ParaView
  and pvbridge with no DCV desktop, isn't built yet.
