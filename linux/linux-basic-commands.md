# Linux Basic Commands — My Notes

## Navigation
```bash
pwd            # current directory
ls             # list files
ls -la         # list all, with details
cd folder      # go into folder
cd ..          # go back one level
cd ~           # home directory
```

## Files & Folders
```bash
mkdir folder        # create folder
touch file.txt      # create empty file
cp file.txt copy.txt   # copy file
mv old.txt new.txt     # move / rename
rm file.txt            # delete file
rm -r folder           # delete folder with contents
cat file.txt           # show file content
```

## Permissions
```bash
chmod +x script.sh   # make executable
chmod 755 file       # rwxr-xr-x
ls -l                # see permissions
```
Permission numbers: read=4, write=2, execute=1.

Every file has three permission groups, in this order:

| Group | Who it means |
|---|---|
| Owner (`u`) | The user who owns the file |
| Group (`g`) | Users in the file's group |
| Others (`o`) | Everyone else |

Example — `rwxr-xr-x` (755) reads as: owner can read/write/execute, group and others can only read/execute.

Common number combinations:

| Number | Permissions | Meaning |
|---|---|---|
| 7 | `rwx` | read + write + execute (4+2+1) |
| 6 | `rw-` | read + write (4+2) |
| 5 | `r-x` | read + execute (4+1) |
| 4 | `r--` | read only |
| 0 | `---` | no permission |

Common examples I use:

| Command | Result | When |
|---|---|---|
| `chmod 755 script.sh` | `rwxr-xr-x` | A script everyone can run, only I can edit |
| `chmod 644 notes.txt` | `rw-r--r--` | A normal file others can read but not change |
| `chmod 700 private/` | `rwx------` | A folder only I can open |
| `chmod 600 secret.txt` | `rw-------` | A private file only I can read/write |

Symbolic form changes one group at a time:

```bash
chmod u+x script.sh   # give owner execute
chmod g-w file.txt    # remove group write
chmod o-r file.txt    # remove others read
chmod a+r file.txt    # give everyone read
```

## System
```bash
whoami         # current user
uname -a       # system info
df -h          # disk space
free -h        # RAM usage
top            # running processes
ps aux         # list processes
```

## Package Management (Debian/Kali/Ubuntu)
```bash
sudo apt update        # refresh package list
sudo apt upgrade       # upgrade packages
sudo apt install nmap  # install a package
```

## Useful Others
```bash
echo "hello"      # print text
history           # previous commands
clear             # clear terminal
grep "text" file  # search inside file
find / -name file # find a file
```

## Safety Rules I Learned
- Before `rm`, run `pwd` and `ls` first — confirm where I am and what will be deleted.
- `rm -rf` is dangerous — double-check before running.
- `sudo` gives full power — use only when needed.
- Always read a command before running it from the internet.

---
*Notes from my Linux basics learning. Python basics are done too — see the python folder.*
