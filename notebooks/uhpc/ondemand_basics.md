# Open OnDemand and shell basics

You'll do almost everything on UHPC through **Open OnDemand**, a website in your Mac's web browser. It gives you a code editor with a command line built in (VS Code), Jupyter notebooks for plotting, and a file manager. It's the same cluster you'd reach with `ssh`, but you don't have to set anything up on your Mac.

## Logging in

You already have a cluster account and have logged in once. From now on you'll use the website, so you won't need the Mac Terminal app.

1. Connect to the Union VPN with the **Cisco Secure Client** app. The cluster's websites only load on the campus network or through the VPN. The one-time VPN setup is in [Getting started on Union HPC](start_here.md).
2. In Safari or Chrome, go to <https://ondemand.hpc.union.edu>.
3. A small sign-in box appears. Type your cluster username (the first part of your Union email address) and your cluster password. Remember that the cluster password is not your Union (Okta) password (see step 0 of the [quickstart](quickstart.md)). The OnDemand dashboard opens.

## The apps you will use

| App | Where in OnDemand | Use it for |
|---|---|---|
| **VS Code** | top menu, **Interactive Apps** → **Servers** → **VS Code** | typing commands, for example CESM's `./create_newcase` and `./case.submit`, editing text files, browsing folders and looking at pictures. It runs on a compute node for 1 to 4 hours (see {ref}`uhpc-vscode` below) |
| **Jupyter** | top menu, **Interactive Apps** → **Servers** → **Jupyter Notebook** | Python notebooks for plotting model output. They run on a compute node for 1 to 4 hours (see {ref}`uhpc-jupyter` below) |
| **Files** | top menu, **Files** → **Home Directory** | uploading and downloading files between your Mac and the cluster |
| **Active Jobs** | top menu, **Jobs** → **Active Jobs** | a web view of your waiting and running batch jobs, the same as the command `squeue -u $USER` (`$USER` stands for your username) |

VS Code is the app you'll use most. It's a text editor that works like any Mac app, with a command line in the bottom half of the same window. I call that command line the **terminal**, and every command in this tutorial goes there. Don't use `ssh` from the Mac Terminal app.

(uhpc-vscode)=
## VS Code

VS Code runs in a browser tab, but the computer behind it is one of the cluster's compute nodes. So the terminal in it is a command line on the cluster, not on your Mac, and the file browser on the left shows the cluster's folders.

### Starting a session

1. In the top menu, click **Interactive Apps** → **Servers** → **VS Code**.
2. Fill in the form:
   - **GPUs**: 0.
   - **Hours**: how long the session lasts, 1 to 4 (default 4). When the hours run out the session stops, and so do any commands still running in its terminal, so save your files before then. Jobs you've submitted with `./case.submit` are separate jobs in the queue, and they keep running.
   - **CPU cores**: 1 to 8. Use 4, which is what the CESM build in the quickstart makes use of.
   - **Folder to open**: type `/usr/local/research/miyawaki/users/<your-username>` with your username in place of `<your-username>`. VS Code shows this folder in its file browser when it opens, and it's where all of your CESM work lives.
3. Click **Launch**. A session is a job like any other, so when the cluster is busy the card says **Queued** for a while. When it says **Running**, click **Connect to VS Code**. VS Code opens in a new browser tab.

OnDemand fills the form with what you used last time, so after the first launch it's usually already right. VS Code also reopens the folder you were last working in.

```{figure} ../../images/uhpc/ood_vscode_form.png
:width: 480px
:alt: The OnDemand VS Code launch form with GPUs 0, Hours 4, CPU cores 4, and Folder to open set to /usr/local/research/miyawaki/users/<your-username>.
The VS Code form, filled in. Your own username goes in the last box.
```

```{figure} ../../images/uhpc/ood_vscode_session.png
:width: 480px
:alt: A green OnDemand session card titled VS Code, showing the number of nodes and cores and the word Running, with a Delete button and a blue Connect to VS Code button.
The session card once it says Running. The Connect to VS Code button at the bottom opens it, and Delete ends the session.
```

### The first time you open it

Two things look odd the first time, and both are fine. The panel on the right called **Chat** belongs to GitHub Copilot, which isn't set up here, so ignore it and don't sign in to anything it offers. And when you open your first terminal (next), VS Code asks whether you trust the authors of the files in the folder. It asks because the files in a folder can run commands, and that's a sensible question to ask about code you downloaded. This is your own folder on the cluster, so click **Trust Folder & Continue**.

```{figure} ../../images/uhpc/vscode_trust.png
:width: 600px
:alt: VS Code with a dialog asking Do you trust the authors of the files in this folder, with a blue Trust Folder and Continue button.
The question VS Code asks when you open your first terminal. Click **Trust Folder & Continue**.
```

### The terminal

Click the menu button (three horizontal lines) at the top left, then **Terminal** → **New Terminal**. A command line opens in the bottom half of the window, already inside the folder you opened, so the prompt ends with that folder's name. Type commands there, or paste them with **Cmd-V**.

The terminal keeps running if you close the browser tab, because it lives on the compute node and not in your browser. To get back to it, go to the dashboard tab, click **My Interactive Sessions** in the top menu, and click **Connect to VS Code**. It's all still there, until the session ends.

```{figure} ../../images/uhpc/vscode_layout.png
:width: 650px
:alt: The VS Code window. The file browser on the left lists the folders archive, cases and scratch. The Welcome page is in the middle, and a terminal at the bottom shows the command ls and its output.
VS Code with a terminal open. The file browser is on the left, the editor is in the middle, and the terminal is at the bottom.
```

(uhpc-editing)=
### Editing files and looking at pictures

You'll edit text files a lot, mostly settings files for CESM. Click the arrow next to a folder in the file browser on the left to open it, and click a file's name to open the file in the editor. It works like any Mac text app: click where you want to type, and copy and paste with **Cmd-C** and **Cmd-V**. Press **Cmd-S** to save. A dot on the file's tab means it has unsaved changes. The saved file is on the cluster right away, so the terminal sees the change. One catch: after you change `~/.bashrc`, type `source ~/.bashrc` in the terminal, because the shell only reads that file when it starts.

To open a file that isn't inside your folder, such as `~/.bashrc` in your home folder, click the menu button, then **File** → **Open File...**, type the path in the box that appears at the top, and press **Enter**. `~` stands for your home folder. The first time you do this, VS Code asks whether to allow untrusted files in the workspace. It's the same question as before, about a single file. Tick **Remember my decision for all workspaces** and click **Open**, and it won't ask again.

Pictures open in the same editor. Click a `.png` file in the file browser, or open it with **Open File...**, and the picture appears in the middle. That's the quickest way to look at a plot, so use it whenever a step says to look at a picture.

### Ending a session

When you're done, go to the dashboard tab, click **My Interactive Sessions**, and click **Delete** on the VS Code card. A session that you leave running keeps its cores until the hours run out, and other people on the cluster could be using them. Deleting it stops any command still running in its terminal. It doesn't touch jobs you've submitted.

(uhpc-jupyter)=
## Jupyter

Jupyter is where you'll look at model output and make plots. If you've used Google Colab, it's the same idea, but it runs on the cluster, right next to your output files.

1. Go to **Interactive Apps** → **Servers** → **Jupyter Notebook**.
2. Fill in the form:
   - **Hours**: how long the session lasts, 1 to 4 (default 4). It stops at the end, so save your notebook before then.
   - **CPU cores**: 1 to 8. Use 2 for plotting.
   - **Conda environment**: leave it as `datascience` (the Python packages already on the cluster).
   - **Partition**: leave it as `hpcc` (the CPU queue).
   - **GPUs**: 0.
3. Click **Launch**. The session waits in the queue for a bit, then shows **Running**. Click **Connect to Jupyter**.
4. JupyterLab opens in a new tab with the **Launcher**. Click **Python 3 (ipykernel)** under **Notebook** to make a new notebook in your home folder. The file browser on the left only shows your home folder, so to open model output, type its full path in your code, for example `xarray.open_dataset('/usr/local/research/miyawaki/users/<your-username>/...')`, with your username in place of `<your-username>`, because Python doesn't understand `$USER` or `$MYROOT`.
5. In the first cell, type `import xarray, netCDF4, matplotlib.pyplot as plt` and press **Shift-Enter**. If no error message appears, it worked.
6. When you're done, save your notebook with **Cmd-S**, then stop the session so it isn't holding a compute node someone else could use: switch to the OnDemand dashboard tab (not the JupyterLab tab and not the VS Code tab), click **My Interactive Sessions** in the top menu, and click **Delete** on the Jupyter session.

The `datascience` environment has xarray, netCDF4 and matplotlib, but **not cartopy** (map projections and coastlines). Plain maps with `plt.pcolormesh(lon, lat, field)` work without it, and you won't need cartopy for this tutorial. Use `datascience` for everything in the getting-started steps.

Both Jupyter and VS Code run on a compute node, so start Jupyter from the Jupyter app rather than from the terminal.

## Shell basics

If you haven't used a command line before, this is the part to practise. Type a command and press **Enter**. Most commands print nothing when they succeed, which feels odd at first, but silence means it worked. In the table, words inside `< >` are placeholders: replace them with a real folder or file name, and don't type the `<` or `>` characters. Where a path shows `<your-username>`, type the first part of your Union email instead.

A safe way to practise is in a folder of your own, where nothing you do can break anything. Type `mkdir -p ~/practice`, then `cd ~/practice`, then `cp ~/.bashrc notes.txt` to get a file to play with. Now try the commands on `notes.txt`: `ls -l`, `less notes.txt` (press **Q** to get out of it), `tail -n 30 notes.txt`, `grep export notes.txt`, `mv notes.txt old_notes.txt`. Type `cd` when you're done to go back to your home folder.

| Command | What it does | What you should see |
|---|---|---|
| `pwd` | print the folder you are in ("working directory") | a path such as `/home/<your-username>` |
| `ls` | list the files in this folder | file and folder names |
| `ls -l` | list with sizes, dates and permissions | one line per file |
| `cd <folder>` | move into a folder | nothing. Check with `pwd` |
| `cd ..` | move up one folder | nothing |
| `cd` | go back to your home folder | nothing |
| `mkdir -p <folder>` | make a folder (and any missing parent folders) | nothing |
| `cp <from> <to>` | copy a file | nothing |
| `mv <from> <to>` | move or rename a file | nothing |
| `less <file>` | read a long text file one page at a time. **Space** goes forward, **B** goes back, **/word** searches, **Q** quits | the file's text |
| `tail -n 30 <file>` | show the last 30 lines of a file (where errors usually are) | the last lines |
| `grep <word> <file>` | show the lines that contain a word | matching lines |

## Useful keys

- **Tab** completes a file or folder name. Type the first few letters and press Tab. If nothing happens, press Tab twice to see the choices. I use this constantly, because it saves typing and avoids typos in long paths.
- **Up arrow** brings back your previous command, so you can fix a typo and run it again.
- **Ctrl-C** stops the command that's running now and gives you back the prompt. It doesn't cancel batch jobs that are already submitted. Use `scancel` for those.
- To paste into the terminal, use **Cmd-V**, as on any Mac web page. To copy text from the terminal, select it with the mouse and press **Cmd-C**. You can't click to move the cursor inside a command, so use the arrow keys for that.

## Paths, variables, modules and permissions

- **Paths.** `/` separates folders. A path starting with `/` is a full path. `~` means your home folder. `.` means "this folder", and `./case.submit` means "run the program `case.submit` in this folder".
- **Variables.** `export MYROOT=/usr/local/research/miyawaki/users/$USER` saves a path under a short name, and `$MYROOT` then stands for it, which saves you typing that long path over and over. `$USER` is already set to your username, so type it as written. Check a variable with `echo $MYROOT`. Variables are forgotten when the shell closes, unless you add the `export` line to `~/.bashrc` (see {ref}`Editing files and looking at pictures <uhpc-editing>`).
- **`source <file>`** runs the commands in a file in your current shell. CESM needs this to load its compilers and libraries: `source /usr/local/research/miyawaki/opt/cesm-deps/ENV.sh`.
- **Modules.** `module load <name>` makes a software package available, `module list` shows what's loaded, and `module avail` shows what exists. `ENV.sh` loads the modules CESM needs for you, so you won't usually type these.
- **Permissions.** `ls -l` starts each line with something like `-rw-r-----`: the first three letters after the first character are your permissions, the next three are your group's, and the last three are everyone else's (`r` read, `w` write, `x` run). If you see `Permission denied`, you're trying to read or change something your account isn't allowed to. Don't try to work around it. Look it up in [When something goes wrong](when_things_go_wrong.md), and if it isn't covered there, email me.
- **Reading errors.** When something fails, read the **first** error message. The last lines are often just other parts of the program stopping because of the first problem. `grep -i error <logfile>` finds error lines in a log. When you email me, copy the exact message rather than describing it, because the exact wording usually tells me what's wrong.

## Where to keep files

| Place | Size limit | Use it for |
|---|---|---|
| your home folder `/home/<your-username>` (`~`) | 20 GB | settings files such as `~/.bashrc` and `~/.cdsapirc`. Keep CESM output out of this folder |
| `/usr/local/research/miyawaki/users/<your-username>` (`$MYROOT`) | soft limit of 300 GB per student | your CESM cases, runs, output and SST files |
| `/scratch` | a separate disk on each compute node, cleaned after 30 days | do not use for CESM |

A case's run folder is about 1.5 GB, and a 3-month CESM run adds about 4 GB of archived output, so space adds up faster than you might expect. After you set `$MYROOT` in step 3 of the [quickstart](quickstart.md), run `du -sh $MYROOT/*` now and then. `du -sh` prints how much space each folder uses.

## Copying files to and from your Mac

Use the **Files** app: open a folder, then use the **Upload** button to send a file from your Mac, or select a file and use **Download** to save it to your Mac's Downloads folder. This is handy for pictures and small files. Model output files are large, so look at them on UHPC with Jupyter instead of downloading them.

## Running jobs

CESM runs as **batch jobs** on the compute nodes. You submit them with `./case.submit` (see the [quickstart](quickstart.md)), and they keep running after you close OnDemand, so you don't need to keep your laptop open. These commands let you check on them:

| Command | What it does |
|---|---|
| `squeue -u $USER` | list your waiting (`PD`) and running (`R`) jobs. If there is no job row under the header, you have no jobs left |
| `sacct -j <jobid>` | show how a finished job ended (`COMPLETED`, `FAILED`, `TIMEOUT`) |
| `scancel <jobid>` | cancel a job |

`$USER` stands for your username, so you can type these commands exactly as shown.

Your VS Code terminal runs on a compute node that's yours for the length of the session, so commands such as `./case.setup`, `./xmlchange`, `./case.build` and the SST script are fine there. Don't run the model itself there. `./case.submit` sends it to the queue as its own job, and that's what you want. Start Jupyter from its own app.

## Optional: an environment with cartopy

You don't need this for the getting-started steps, and a failed install can fill your home folder, so leave it until you want it. When you want coastlines on your maps, you can make your own Python environment once. Do this in the VS Code terminal:

```bash
module load python/miniforge
mamba create -n geo -c conda-forge python=3.12 jupyterlab ipykernel cartopy xarray netcdf4 matplotlib
```

It asks `Proceed ([y]/n)?`. Type `y` and press Enter. The install uses about 2-3 GB of your 20 GB home folder (it goes in `~/.conda/envs/geo`). After that, type `geo` instead of `datascience` in the **Conda environment** box of the Jupyter form. `jupyterlab` has to be in the list above, or the Jupyter session won't start.
