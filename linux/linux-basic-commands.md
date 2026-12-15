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
- `rm -rf` is dangerous — double-check before running.
- `sudo` gives full power — use only when needed.
- Always read a command before running it from the internet.

---
*Notes from my Linux basics learning. Next: Python.*
