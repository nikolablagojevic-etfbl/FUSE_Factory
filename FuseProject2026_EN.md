# Project Assignment: Industrial Plant Simulator as a FUSE File System

## 1. Goal

Implement a FUSE file system that simulates an industrial plant. An industrial plant is a hierarchical set of electric motor controllers that drive the industrial conveyor belt, tools and other machine parts of the plant...
Besides driving a motor, motor controllers can communicate with and control other motor controllers over industrial protocols (CAN, EtherCAT...), so they are represented as directories, while their parameters are represented as files.

The plant configuration and the catalog of possible controller parameters are loaded from XML files. New controllers and parameters can be added through operations on the FUSE file system.

This is a simulation; the system does not control a real motor or real industrial equipment, although that would be feasible.

---

## 2. File structure

Recommended configuration structure:

```text
config/
├── plant.xml
├── parameter-catalog.xml
└── controllers/
    ├── line-1.xml
    └── motor-a.xml
```

- `plant.xml` describes the controller hierarchy.
- `parameter-catalog.xml` describes the parameters that can be added to a controller.
- The XML files in `controllers/` describe the parameters that have already been added to an individual controller.

### Example tree after mounting

```text
/mount/plant
└── line-1/
    └── motor-a/
        ├── state
        ├── temperature
        ├── velocity
        └── acceleration
```

---

## 3. Roles and access rules

The system supports the following roles:

```text
other < user < admin
```

The role given in `<Read>` or `<Write>` is the **lowest role** that has the permission. That role and all higher roles get access.

For example:

```xml
<Read role="user"/>
```

allows reading for the roles `user` and `admin`, but not for `other`.

For writing, both conditions must be met:

1. the parameter has `writeable="true"`;
2. the user's role has write permission according to `<Write>`.

If `writeable="false"`, nobody can write the parameter, including the administrator.

For a simpler initial implementation, the role can be set through configuration or given when the program is started. The way the role is assigned must be documented.

---

## 4. Parameter catalog

The file `config/parameter-catalog.xml` describes all the parameters that can be added to a controller. The catalog does not mean the parameters have already been added to every controller.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ParameterCatalog>
    <!-- Parameters from the supplied list -->

    <Parameter
        name="position"
        id="290"
        type="SINT64"
        defaultValue="0"
        writeable="false">
        <Access>
            <Read role="user"/>
        </Access>
    </Parameter>

    <Parameter
        name="velocity"
        id="291"
        type="FLOAT32"
        defaultValue="0.0"
        writeable="false">
        <Access>
            <Read role="user"/>
        </Access>
    </Parameter>

    <Parameter
        name="acceleration"
        id="292"
        type="FLOAT32"
        defaultValue="0.0"
        writeable="false">
        <Access>
            <Read role="user"/>
        </Access>
    </Parameter>

    <Parameter
        name="torque"
        id="294"
        type="FLOAT32"
        defaultValue="0.0"
        writeable="false">
        <Access>
            <Read role="user"/>
        </Access>
    </Parameter>

    <Parameter
        name="torqueActMotor"
        id="150"
        type="FLOAT32"
        defaultValue="0.0"
        writeable="false">
        <Access>
            <Read role="user"/>
        </Access>
    </Parameter>

    <!-- Additional simulation parameters -->

    <Parameter
        name="temperature"
        id="1003"
        type="FLOAT32"
        defaultValue="25.0"
        writeable="false">
        <Access>
            <Read role="user"/>
        </Access>
    </Parameter>

    <Parameter
        name="velocityLimit"
        id="1004"
        type="FLOAT32"
        defaultValue="100.0"
        writeable="true">
        <Access>
            <Read role="user"/>
            <Write role="user"/>
        </Access>
    </Parameter>

    <Parameter
        name="accelerationLimit"
        id="1005"
        type="FLOAT32"
        defaultValue="10.0"
        writeable="true">
        <Access>
            <Read role="user"/>
            <Write role="user"/>
        </Access>
    </Parameter>

    <Parameter
        name="temperatureLimit"
        id="1006"
        type="FLOAT32"
        defaultValue="80.0"
        writeable="true">
        <Access>
            <Read role="user"/>
            <Write role="user"/>
        </Access>
    </Parameter>

    <Parameter
        name="torqueLimit"
        id="1007"
        type="FLOAT32"
        defaultValue="10.0"
        writeable="true">
        <Access>
            <Read role="user"/>
            <Write role="user"/>
        </Access>
    </Parameter>
</ParameterCatalog>
```

`position`, `velocity`, `acceleration`, `torque`, `torqueActMotor` and `temperature` are read-only in the catalog. Parameters whose name ends in `Limit` can be written by `user` and `admin`, in line with the role hierarchy.

`velocity` and `acceleration` are required for the motor to move into the `ready` state, so, unlike the other parameters in the catalog, they can change in the simulator implementation while the motor is running. Writing to them while the motor is in the `running` state is rejected, because they are managed by the simulation.

---

## 5. XML configuration examples

### 5.1. Plant hierarchy: `config/plant.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Plant name="factory">
    <Controller id="line-1" config="controllers/line-1.xml">
        <Controller id="motor-a" config="controllers/motor-a.xml"/>
    </Controller>
</Plant>
```

This describes the structure:

```text
/plant
└── line-1/
    └── motor-a/
```

The controller hierarchy is a tree: a controller has at most one parent and there must be no cycles.

### 5.2. Line configuration: `config/controllers/line-1.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Controller id="line-1"/>
```

### 5.3. Motor configuration: `config/controllers/motor-a.xml`

The parameters listed in this file have been added to the motor. Their definitions, types and permissions are taken from the catalog.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Controller id="motor-a">
    <ParameterRef name="temperature"/>
    <ParameterRef name="velocity"/>
    <ParameterRef name="acceleration"/>
</Controller>
```

`state` is not written into this XML as an ordinary parameter. It is a system file that the FUSE implementation provides for every controller.

---

## 6. Creating controllers and parameters

The administrator can create a controller with the `mkdir` command:

```bash
mkdir /mount/plant/line-1/motor-b
```

A new controller starts with no parameters added. Only the system file exists in it:

```text
/mount/plant/line-1/motor-b/state
```

Parameters are added by creating a file whose name comes from the catalog. For example:

```bash
touch /mount/plant/line-1/motor-b/temperature
touch /mount/plant/line-1/motor-b/velocity
touch /mount/plant/line-1/motor-b/acceleration
```

When a parameter is added, its initial value is set to the `defaultValue` from the catalog.

An attempt to create a name that does not exist in the catalog must be rejected. Adding a parameter that already exists again must return an error such as `EEXIST`.

In the minimal version, new controllers and parameters may exist only while the FUSE system is running. If persistence is required, the `mkdir`, parameter creation and parameter deletion operations must update the XML configuration on disk.

---

## 7. The `state` file and motor states

Every controller has a system file called `state`. It is always present, read-only for reading the state, and it can accept only certain commands in certain states.

Allowed states:

```text
invalid
valid
ready
running
```

### State transitions

| Current state | Event | New state |
|---|---|---|
| `invalid` | Any parameter is added | `valid` |
| `valid` | `temperature`, `velocity` and `acceleration` have been added | `ready` |
| `ready` | The command `run` is written | `running` |
| `running` | The command `stop` is written | `ready` |
| `valid` or `ready` | Any parameter is removed | The state is recalculated |

`invalid` means the controller has no parameters added. As soon as at least one parameter is added, the state becomes `valid`, unless all three required parameters are already present, in which case it becomes `ready`.

### Recalculating the state on deletion

Because `state` depends on the parameters, the state is determined again after a parameter is deleted:

- no parameters → `invalid`;
- at least one parameter, but one of the required parameters is missing → `valid`;
- `temperature`, `velocity` and `acceleration` are present → `ready`.

Deleting a required parameter while the motor is `running` must be rejected. The motor is first stopped with the `stop` command, and then the parameter can be deleted.

`state` cannot be deleted. Commands that are not allowed in the current state, such as `run` in the `invalid` state, must be rejected.

Examples:

```bash
cat /mount/plant/line-1/motor-a/state
```

Might return:

```text
ready
```

Starting and stopping:

```bash
echo run > /mount/plant/line-1/motor-a/state
echo stop > /mount/plant/line-1/motor-a/state
```

Writing to `state` is a special case: these are commands that change the state, not an arbitrary change of a text value.

---

## 8. Motor simulation

When the motor moves to `running`, a background task updates `temperature`, `velocity` and `acceleration` every 500 ms.

At each simulation step a random change is added:

| Parameter | Random change per step | Lower bound |
|---|---:|---:|
| `temperature` | from −0.5 to +0.5 | none |
| `velocity` | from −2.0 to +2.0 | 0 |
| `acceleration` | from −0.5 to +0.5 | 0 |

Calculating `velocity` and `acceleration`:

```text
new value = max(0, old value + random change)
```

Temperature may be negative. These bounds are meant for the simulation and are not a model of how a real motor behaves.

While the state is `running`:

- the simulator updates these three parameters;
- manually writing to `temperature`, `velocity` and `acceleration` is not allowed;
- writing the `stop` command stops the simulator;
- `velocity` and `acceleration` are set to `0`;
- `temperature` keeps its last value;
- the state becomes `ready`.

Updating the parameters and handling the `stop` command must be synchronised so that the simulation does not change values after stopping. Access to shared values must be protected with a synchronisation mechanism, such as a mutex.

---

## 9. Parameter file format and size

Parameters are read and written as text, so that commands like `cat` and `echo` can be used. For example:

```bash
cat /mount/plant/line-1/motor-a/velocity
```

```bash
echo 25.5 > /mount/plant/line-1/motor-a/velocityLimit
```

`defaultValue` is used when the parameter is first added. For a writeable parameter, `echo` sets a new value, provided the role and the parameter's state allow it.

The file size reported by FUSE is determined by the parameter's type, not by the number of characters in its text representation. For example:

| Type | Reported size |
|---|---:|
| `FLOAT32` | 4 bytes |
| `SINT64` | 8 bytes |

Because values are transferred as text, the number of characters returned by `read` can differ from `st_size`. This must be documented and implemented consistently.

The types the catalog currently uses are `FLOAT32` and `SINT64`. The parser and the read/write operations must reject values that do not match the type.

---

## 10. `chmod` and directory permissions

Parameter files are not executable programs and do not have execute permission. Directories have execute permission because it is required to search them and access their contents.

`chmod` does not change the access rules in the XML. For the basic project, `chmod` on controllers and parameters returns `EPERM` or `EOPNOTSUPP`. The FUSE implementation itself checks the role, `writeable` and the current state of the motor.

---

## 11. Required functions of the FUSE implementation

The implementation must support at least:

- loading and validating the XML configuration;
- `getattr` for directory and file metadata;
- `readdir` for listing contents;
- reading parameters and `state`;
- writing parameters and commands to `state`;
- `mkdir` for creating controllers;
- `create` or an equivalent operation for adding a parameter from the catalog;
- `unlink` for deleting an added parameter, following the rules for `state`;
- checking roles and value types;
- appropriate errors.

Error examples:

| Situation | Possible error |
|---|---|
| The path does not exist | `ENOENT` |
| The user has no access permission | `EACCES` |
| Wrong value or command | `EINVAL` |
| The parameter already exists | `EEXIST` |
| Forbidden deletion or `chmod` | `EPERM` |
| Writing to a parameter managed by the simulation | `EBUSY` or `EACCES` |

---

## 12. Configuration validation

At startup, an invalid configuration must be rejected, including:

- malformed XML;
- a controller XML file that does not exist;
- an unknown type or role;
- a duplicate parameter name in the catalog or in a controller;
- an invalid `defaultValue`;
- a cycle in the controller tree;
- a controller or parameter name that is invalid for a path.

---

## 13. Usage examples

Assume the system is mounted at `/mount` and the user has the `admin` role.

Creating a motor:

```bash
mkdir /mount/plant/line-1/motor-b
```

Initially:

```bash
cat /mount/plant/line-1/motor-b/state
```

```text
invalid
```

Adding the required parameters:

```bash
touch /mount/plant/line-1/motor-b/temperature
touch /mount/plant/line-1/motor-b/velocity
touch /mount/plant/line-1/motor-b/acceleration
```

The state becomes:

```text
ready
```

Starting the motor:

```bash
echo run > /mount/plant/line-1/motor-b/state
```

While the motor is running, the values of `temperature`, `velocity` and `acceleration` change every 500 ms.

Stopping the motor:

```bash
echo stop > /mount/plant/line-1/motor-b/state
```

After stopping, `velocity` and `acceleration` are `0`, the temperature keeps its last value, and `state` is `ready`.

---

## 14. Testing

The demonstration must check at least:

1. Correct loading and display of the tree.
2. Creating a controller with `mkdir`.
3. The initial state `invalid`.
4. Adding parameters from the catalog and assigning their initial values.
5. The transition to `ready` after all three required parameters have been added.
6. Rejecting `run` before the motor becomes `ready`.
7. Starting the simulation with the `run` command.
8. The three simulated parameters changing every 500 ms.
9. No negative values for `velocity` and `acceleration`.
10. Stopping with the `stop` command.
11. Setting `velocity` and `acceleration` to `0`, while keeping the temperature.
12. Rejecting writes to a read-only parameter.
13. Checking role permissions and value types.
14. Deleting parameters and recalculating the state.

---

## 15. Submission

The submission must include:

- the source code of the FUSE implementation;
- example XML configuration files;
- the parameter catalog;
- instructions for compiling, running and mounting;
- a description of the roles and access rules;
- tests or a script for a manual demonstration.
