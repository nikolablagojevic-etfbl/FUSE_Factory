# FUSE_Factory project

## Abstract

The goal of this project is to abstract the components of a factory into a virtual
filesystem, representing every production line and motor (controller) as a directory
and its parameters as files, demonstrating the same concept behind the Linux
operating system's "everything is a file" model. The core of this project lies in
implementing numerous FUSE functions, which are explored below.

```
mnt/
└── line-1/
    ├── state
    └── motor-a/
        ├── state
        ├── temperature
        ├── velocity
        └── acceleration
```

## Requirements & Objectives

From this project, it is required that we simulate the operation of a factory. A
factory consists of production lines, which in turn consist of several
motors/controllers that may contain their own sets of parameters. All information on
the configuration of the factory is contained in XML files within the `config/`
folder. We have `parameter-catalog.xml`, which contains XML tags with all the possible
parameters a controller/motor may have. Besides this file, we have `plant.xml`, which
contains the general layout of the factory. In this file, production lines and the
motors contained within them are specified. From here, we construct the general
structure of our filesystem, where the parameters of each controller are read from
its own XML file in `config/controllers/` and then mirrored to files within our FUSE
filesystem. To build our system, we had to implement a custom XML parser to validate
the files in our `config/` directory, extract the needed information and initialise
the equivalent data structures that we use in our program to build the system.

To successfully simulate the operation of a factory, all components had to be
modelled with the corresponding data structures. These models, as well as their
initialising functions, are contained within the `src/model/` directory of the
project.

The factory is simulated on a single thread. For the sake of preventing memory
inconsistencies, we have one mutex that protects the whole in-memory model of the
factory. The simulation thread holds it for one simulation step, and every FUSE
function holds it while it works with the model, so a value is never read while it
is only half updated.

## Project structure

| Path | Contents |
|---|---|
| `src/main.c` | reads the `--role` argument, loads the configuration and calls `fuse_main` |
| `src/fs/` | the FUSE functions (`fs_ops.c`) and the translation of a path into a node of the tree (`path.c`) |
| `src/model/` | types and roles (`types.c`), parameter catalog (`catalog.c`), controllers and their states (`controller.c`), the plant and its mutex (`plant.c`) |
| `src/xml/` | our own small XML parser (`xml_parser.c`) |
| `src/config/` | loading and validation of the XML configuration (`config.c`) |
| `src/sim/` | the simulation thread (`sim.c`) |
| `src/tests/` | unit tests `test_model.c` and `test_config.c` |
| `config/` | example configuration: `plant.xml`, `parameter-catalog.xml`, `controllers/line-1.xml`, `controllers/motor-a.xml` |
| `tests/test_fs.sh` | integration test that mounts the filesystem and tests it with shell commands |

## Building & running

The project needs `cmake` (3.16+), a C compiler, `pkg-config` and **libfuse3**
(on Ubuntu/Mint: `sudo apt install cmake build-essential pkg-config libfuse3-dev fuse3`).
From the project root:

```bash
cmake -S . -B build
cmake --build build
```

This produces three programs: `build/fuse_factory` (the filesystem) and the unit
tests `build/test_model` and `build/test_config`.

The program must be started from the project root, because it reads its
configuration from the relative folder `config`:

```bash
./build/fuse_factory --role=admin -f mnt
```

- `--role=other|user|admin` (or `--role admin`) sets the role we work with. If it is
  omitted, the role is **admin**. An unknown role, or `--role` without a value, stops
  the program with an error.
- `-f` keeps the program in the foreground. All other options are passed on to libfuse.
- `mnt` is the mount point (an empty folder).

At start-up the program prints the loaded tree. If the configuration is not valid, it
prints `Error in configuration: ...` with the file name and line number and exits
without mounting. To unmount, from another terminal:

```bash
fusermount3 -u mnt
```

## Roles & access rules

The role is assigned once, at start-up, with `--role`, and it applies to every
operation on the mounted filesystem. Roles are ordered `other < user < admin`.

- The role in `<Read role="..."/>` and `<Write role="..."/>` in the catalog is the
  **lowest** role that is allowed. `Read role="user"` means that `user` and `admin`
  can read, but `other` cannot. If `<Read>` or `<Write>` is missing, nobody may do it.
- Writing needs both `writeable="true"` **and** a high enough role. A parameter with
  `writeable="false"` cannot be written by anyone, not even `admin`.
- Changing the structure (`mkdir`, `rmdir`, creating parameters with `touch`,
  removing them with `rm`) is allowed only to **admin**; other roles get `EACCES`.
- The `state` file can be read and written (`run`/`stop`) by every role.
- Every role can list the files with `ls`, even when it cannot read their values.
- `chmod` and `chown` always return `EPERM`, since access is defined by the catalog.

The rules are also visible in `ls -l`: a writeable parameter is `rw-r--r--`, a
read-only one `r--r--r--`, and a controller `drwxr-xr-x`.

## Parameter catalog

Taken from `config/parameter-catalog.xml`. The catalog defines no units.

| Name | id | Type | Default | Read | Write | writeable |
|---|---|---|---|---|---|---|
| `position` | 290 | SINT64 | 0 | user | – | false |
| `velocity` | 291 | FLOAT32 | 0.0 | user | – | false |
| `acceleration` | 292 | FLOAT32 | 0.0 | user | – | false |
| `torque` | 294 | FLOAT32 | 0.0 | user | – | false |
| `torqueActMotor` | 150 | FLOAT32 | 0.0 | user | – | false |
| `temperature` | 1003 | FLOAT32 | 25.0 | user | – | false |
| `velocityLimit` | 1004 | FLOAT32 | 100.0 | user | user | true |
| `accelerationLimit` | 1005 | FLOAT32 | 10.0 | user | user | true |
| `temperatureLimit` | 1006 | FLOAT32 | 80.0 | user | user | true |
| `torqueLimit` | 1007 | FLOAT32 | 10.0 | user | user | true |

`FLOAT32` values are shown with two decimals (e.g. `25.00`), `SINT64` as whole numbers.

## Implemented FUSE functions

All of them are in `src/fs/fs_ops.c` and registered in the `fs_operations` structure.
Every function that touches the model locks the mutex, and translates the path into
a node (root, controller, parameter or `state`) with `resolve_path` from `src/fs/path.c`.

| Function | What it does | Errors |
|---|---|---|
| `init` | remembers the mount time and starts the simulation thread (`sim_start`) | – |
| `destroy` | stops the simulation thread and waits for it (`sim_stop`) | – |
| `getattr` | controllers are directories (`0755`); parameters are files (`0644` or `0444`, by `writeable`) with `st_size` equal to the size of their type; `state` is `0644` | `ENOENT` |
| `readdir` | lists the child controllers and, inside a controller, `state` and its parameters | `ENOENT` |
| `open` | checks the read/write rights of the role and sets `direct_io` | `ENOENT`, `EISDIR`, `EACCES` |
| `read` | returns the value as text with a newline (e.g. `25.00`, `ready`) | `ENOENT` |
| `write` | to `state`: the `run`/`stop` command; to a parameter: the new value, parsed by its type | `EINVAL` (bad command or value, offset ≠ 0, i.e. `>>`), `EACCES`, `EISDIR`, `ENOENT` |
| `truncate` | allowed only to size 0 (needed by `echo x > file`), after a rights check | `EINVAL`, `EACCES`, `EISDIR`, `ENOENT` |
| `mkdir` | creates a new, empty controller (state `invalid`) | `EACCES`, `EEXIST`, `EINVAL` (bad name), `ENOENT`, `ENOTDIR`, `ENOSPC` |
| `rmdir` | removes an empty controller | `EACCES`, `EBUSY` (root or `running`), `ENOTEMPTY`, `ENOENT`, `ENOTDIR` |
| `create` | (`touch`) adds a parameter from the catalog with its `defaultValue` | `EACCES`, `EEXIST`, `EINVAL` (not in the catalog), `EPERM` (in the root), `ENOENT`, `ENOTDIR`, `ENOSPC` |
| `unlink` | (`rm`) removes a parameter and recalculates the state | `EACCES`, `EPERM` (`state`), `EBUSY` (required parameter while `running`), `EISDIR`, `ENOENT` |
| `utimens` | does nothing, only lets `touch` on an existing file succeed | `ENOENT` |
| `chmod`, `chown` | always refused | `EPERM`, `ENOENT` |

## XML parsing

Instead of a library such as libxml2, we wrote our own small parser
(`src/xml/xml_parser.c`). `xml_parse_file` reads the whole file into memory and walks
through it character by character, counting lines so that every error can name the
line it occurred on. It skips the `<?xml ... ?>` declaration and comments, and
`parse_element` recursively reads each element: its name, its attributes (in `"` or
`'` quotes), and then either `/>` or its children up to the closing tag. The result is
a tree of `XmlNode` structures, from which attributes are read with `xml_get_attr`.
The parser rejects unclosed or mismatched tags, attributes without quotes, duplicate
attributes and more than one root element.

From this tree, `config_load` in `src/config/config.c` builds our model:

- **`parameter-catalog.xml` → the catalog.** Every `<Parameter>` must have `name`,
  `id`, `type`, `defaultValue` and `writeable`, and its roles are read from `<Access>`.
- **`plant.xml` → the controller tree.** Nested `<Controller id="..." config="...">`
  elements become nested directories.
- **`controllers/*.xml` → the parameters of each controller.** The file named in
  `config` must contain `<Controller id="...">` with the same id, and every
  `<ParameterRef name="..."/>` adds a parameter from the catalog with its `defaultValue`.

The configuration is validated at start-up, and any error stops the program before
it mounts: invalid XML or a missing file, a wrong root element or unknown element, a
missing attribute or invalid `id`, an unknown type or role, a `defaultValue` that does
not match the type, a parameter defined twice, a `ParameterRef` to a parameter that is
not in the catalog, a controller id that appears twice anywhere in the tree (which
also rules out cycles), and invalid names (empty, too long, containing `/`, or equal
to `.`, `..` or `state`).

## Controller states

Every controller has a `state` file. The state is calculated by
`controller_update_state` in `src/model/controller.c`:

| State | When |
|---|---|
| `invalid` | the controller has no parameters |
| `valid` | it has parameters, but not all three of `temperature`, `velocity` and `acceleration` |
| `ready` | it has all three required parameters |
| `running` | after the `run` command |

The commands are written with `echo ... > state`. `run` is accepted only in `ready`,
and `stop` only in `running`: it sets `velocity` and `acceleration` to 0, keeps
`temperature`, and returns the controller to `ready`. Anything else returns `EINVAL`.
The state is recalculated after every `touch` and `rm` of a parameter. While a
controller is `running`, its required parameters and the controller itself cannot be
removed (`EBUSY`).

## Simulation

The simulation lives in `src/sim/sim.c`. When the filesystem is mounted, `fs_init`
calls `sim_start`, which creates a single thread with `pthread_create`. This thread
runs `sim_loop`: it sleeps for 500 ms, locks the mutex, walks through the whole tree
and calls `sim_step` for every controller in the `running` state, then unlocks the
mutex. `sim_step` changes the values by a random amount:

- `temperature` by ±0.5,
- `velocity` by ±2.0, never below 0,
- `acceleration` by ±0.5, never below 0.

The single mutex is `lock` in the `Plant` structure (`src/model/plant.h`). Both the
simulation thread and every FUSE function lock it, so they never work on the model at
the same time. The `stop` command is executed in `fs_write` under this same mutex, so
when the thread gets the mutex again the controller is no longer `running` and its
values stay as `stop` left them. Values of `temperature`, `velocity` and
`acceleration` cannot be written by hand, because they are `writeable="false"` in
the catalog. On unmount, `fs_destroy` calls `sim_stop`, which tells the thread to
finish and waits for it with `pthread_join`.

## File size and direct_io

For a parameter, `getattr` reports `st_size` as the size of its type: 4 bytes for
`FLOAT32` and 8 for `SINT64`. However, `read` returns the value as text (`25.00\n` is
6 bytes), so the number of bytes read differs from `st_size`. For this reason, `open`
and `create` set `direct_io`. With it, the kernel ignores `st_size` and its cache and
passes every read straight to our program, so `cat` always shows the whole, fresh
value, which matters since the simulation keeps changing it.

## Example session

In the first terminal, from the project root:

```bash
./build/fuse_factory -f mnt
```

In a second terminal:

```bash
cd mnt/line-1
mkdir motor-b
cat motor-b/state                     # invalid
touch motor-b/temperature
cat motor-b/state                     # valid
touch motor-b/velocity motor-b/acceleration
cat motor-b/state                     # ready
echo run > motor-b/state
cat motor-b/temperature motor-b/velocity motor-b/acceleration
sleep 1
cat motor-b/temperature motor-b/velocity motor-b/acceleration   # the values have changed
echo stop > motor-b/state
cat motor-b/velocity motor-b/acceleration                       # 0.00 0.00
```

`motor-a` from the configuration is already `ready`, so it can be started straight
away with `echo run > mnt/line-1/motor-a/state`. Finally, leave `mnt` and unmount it
with `fusermount3 -u mnt`.

## Testing

After building, from the project root:

```bash
./tests/test_fs.sh
```

The script runs the unit tests and then mounts and unmounts the filesystem by
itself. It does not use the `mnt/` folder and does not change `config/`: it copies the
configuration into a temporary folder in `/tmp`, mounts there and deletes it at the
end. It needs `fusermount3` and `python3`, and it ends with `ALL 76 CHECKS PASSED`.

The tests cover the XML parser and invalid configurations, the tree built from XML,
access rights for all three roles, `mkdir`/`touch`/`rm`/`rmdir`, the state transitions
and refused commands, the changing values while `running` (velocity and acceleration
never negative), the values after `stop`, refused writes of wrong types, `chmod` and
`chown`, and a clean exit after unmount while a motor is still running.

## Future considerations
The current version of the project (version 1.0.0) does not save changes made in the virtual filesystem. Namely, a user may be able to add a new controller/motor by creating a new directory using the mkdir function and may add new parameters as files using the touch functionality in the terminal. However, when unmounting, the changes made do not persist. A future improvement should consider mirroring the changes made within the FUSE filesystem back into the XML file so the new state is saved.
