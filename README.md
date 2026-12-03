# DSH - Distributed Shell and Copy Utility
**Version 2.2**

## Overview
DSH (Distributed Shell) is a command-line utility for executing commands and copying files across multiple remote hosts concurrently. It supports parallel execution, color output, and uses a plain [Ansible INI inventory](https://docs.ansible.com/ansible/latest/reference_appendices/config.html#inventory) as its host list, so the same file drives both `dsh`/`dcp` and `ansible -i hostlist ...`.

## Installation

1. Clone the repository:
   ```sh
   git clone https://github.com/Immaridel/dsh.git
   cd dsh
   ```

2. Make the script executable:
   ```sh
   chmod +x dsh
   ```

3. Move it to a directory in your PATH (optional):
   ```sh
   mv dsh /usr/local/bin/
   ```

4. Create a host list file (see below) and set its path in `.dshrc`.

## Configuration

DSH reads `~/.dshrc` at startup (set the `DSHRC` environment variable to
put it elsewhere). Everything in it is a plain shell variable:

- HOSTLIST: Path to the host list file (required)
- PAR: How many clients are contacted at a time (default 8, `-j` overrides)
- CT: Seconds before ssh gives up on an unresponsive client (default 3)
- COL: Width of the right-aligned client-name column (default 50)
- SSH_OPTS: Extra options handed to ssh and scp
- CM_PATH: Path template for the per-client ssh control socket
- RED, LRED, GREEN, LIME, CYAN, LCYAN, YELLOW, LYELLOW, END: the ANSI colour escapes used in output

Example `.dshrc`:
```sh
HOSTLIST=~/bin/dsh/hostlist
SSH_OPTS="-i ~/.ssh/id_rsa"
```

## Host List Format

The host list is a standard Ansible INI inventory: groups are `[name]`
sections, hosts are one per line, and group metadata travels as host
variables. `dsh` reads two of them — `owner` and `desc`, shown by `-d` —
while Ansible and the rest of the infrastructure are free to add any others
(`ansible_user`, `ansible_python_interpreter`, ...).

```ini
# Decommissioned clients stay in the file, commented out, instead of
# carrying an ,off, flag; commented lines are ignored by dsh and Ansible.
cerbcl014 owner=Unix desc="decommissioned client, kept for the record"

[gamma]
cerbcl01 owner=Unix desc="SSH Client Test"

[wave1]
cerbcl03 owner=Unix desc="Production Client Test"

[prod]
cerbcl07 owner=Unix desc="Production Client Test"

[os:children]
gamma
wave1
prod

[prod:vars]
ansible_user=tom
```

Group names are arbitrary; the old fixed OS/System columns are gone. The
`[name:children]` sections build any hierarchy you need (an `all` group
always exists implicitly).

## Usage

### dsh
```sh
dsh [options]
```

#### Options
- `-f`, `--hostlist=`: Specify the host list file
- `-g`, `--group=`: Client selection, an Ansible group pattern. `groups` lists all groups. If not specified, every client in the hostlist is used
- `-c`: Command to run on remote clients
- `-u`, `--user=`: Connect to every client as this ssh user (overrides `REMOTE_USER` and the `vio` `padmin` account)
- `-j`, `--jobs=`: Run against N clients at a time (default 5, or `PAR` in `.dshrc`)
- `-d`, `--details`: Display detailed information about clients (name, owner, description), comma separated
- `-v`, `--verbose`: Also show stderr and the exit status of any client that failed
- `-h`, `--help`: Display help information
- `-V`, `--version`: Print the version
- Client names may be given bare on the command line, or after `--`

#### Group patterns
`-g` takes the same pattern language as `ansible -i hostlist <pattern>`:

| Pattern | Meaning |
|---|---|
| `wave1,wave2` or `wave1:wave2` | union of the two groups |
| `wave3:&prod` | clients in both `wave3` and `prod` |
| `all:!test` | every client except those in `test` |
| `wave*`, `cerbcl0?`, `cerbcl01[0-2]` | name wildcards |
| `os` | a group, including `[os:children]` groups |
| `groups` | list every group name |

If no `-g` is given, every client in the file is used, except those
commented out. Clients that belong to the `vio` group are VIO servers.
The login account, first match wins: `-u`, then `REMOTE_USER`, then `padmin`
for `vio` clients; every other client uses the normal ssh login.

### dcp (Distributed Copy)
```sh
dcp [options]
```

#### Options
- `-f`, `--hostlist=`: Specify the host list file
- `-g`, `--group=`: Client selection, an Ansible group pattern (see above). If not specified, every client in the hostlist is used
- `-s`, `--source=`: Source file to copy
- `-d`, `-t`, `--dest=`, `--destination=`, `--targ=`: Destination path on remote hosts (`-t` is dcp's other spelling of `-d`)
- `-u`, `--user=`: Copy to every client as this ssh user (overrides `REMOTE_USER` and the `vio` `padmin` account)
- `-j`, `--jobs=`: Run against N clients at a time (default 5, or `PAR` in `.dshrc`)
- `-v`, `--verbose`: Enable verbose output
- `-h`, `--help`: Display help information

Source and destination may also be given as two bare arguments.

## Examples

### Run a command on multiple clients
```sh
dsh -g wave1,wave2 -c "uptime"
```

### Run as a specific ssh user
```sh
dsh -g wave1 -c "last | grep reboot" -u proxy
```

### Copy as a specific ssh user
```sh
dsh --copy -g wave1,wave2 -s "/tmp/users" -d "/home/users" -u proxy
```

### Intersect two groups (old `-o wave3 -g prod`)
```sh
dsh -g 'wave3:&prod' -c "uptime"
```

### Exclude a group
```sh
dsh -g 'env:!test' -c "uptime"
```

### Copy a file to multiple hosts
```sh
dcp -g 'wave3:&prod' -s /tmp/script.sh -d /tmp/script.sh
```

### Run a command on clients from the command line
```sh
dsh cerbcl01 cerbcl02 -c "uptime"
```

### List all clients in a group
```sh
dsh -g test
```

### Display detailed information about clients in a group
```sh
dsh -g 'wave3:&prod' -d
```

### List all groups
```sh
dsh -g groups
```

## Output

- Each line of output is prefixed with the hostname, right-aligned in a column sized to the longest client name.
- Output is colored when writing to a terminal.

## Exit Status
- 0: Success
- 1: Error or usage information
- Other: Maximum exit status of the remote commands

## Security Considerations
- Ensure that you have the necessary permissions to execute commands and copy files on remote hosts.
- Be cautious when using wildcards in group patterns to avoid unintended execution on multiple hosts.
- Always review the list of targeted clients before running commands, especially for destructive operations.

## Support and Contributions
- For issues, feature requests, or contributions, please visit the GitHub repository: [https://github.com/Immaridel/dsh](https://github.com/Immaridel/dsh)

## Acknowledgments
- dsh and dcp were originally written by Steven Cameron in 2016.
