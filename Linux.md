# Linux Handbook

> A practical, command-by-command guide to the Linux command line.
> Combined from d-libro "Linux Introduction" (https://d-libro.com/course/linux-introduction/) and the University of Leicester / NJIT "Linux Tutorial".

# Introduction

## What is an Operating System? :

An operating system (OS) is the main software between you and the computer hardware. It manages the CPU, memory, disk and devices, and it lets other programs run safely.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/what-is-os-id201110010110.webp)

You normally do not talk to the hardware directly. The OS gives every program a simple set of services instead.

## CUI and GUI :

A computer can be controlled in two ways :

i. CUI (Character User Interface) : you type commands in a terminal. It is fast, scriptable and light on memory.
ii. GUI (Graphical User Interface) : you click windows and icons. It is easier to learn but slower for repeated jobs.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/cui-and-gui-id201110010210.webp)

This handbook uses the CUI, because most servers have no screen and are managed from the command line.

## Linux Distributions :

Linux is an open-source operating system managed by multiple organizations and programmers through different versions called Linux Distributions.

Each distribution includes the Linux kernel, GNU utilities, and a package manager. They share common features but may differ in functionality, commands, and package management.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/linux-distributions-id201110010310.webp)

## Package Managers :

For Linux OS, there are two types of package managers based on distributions : Debian-based and RPM-based.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/package-manager-id201110010410.webp)

When you run the commands, the package managers start to communicate with their respective repositories, retrieve updated versions of programs, and install them onto your computer.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/020-image-insert/linux-os-distributions-and-package-managers-id201110010410-img01.webp)

## Kernel and Shell :

Kernel is the core of an operating system that manages all computer resources.

Shell is a command-line interface (CLI) that acts as a bridge between the user and the kernel, allowing users to interact with the operating system through commands.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/kernel-and-shell-id201110010510.webp)

## Command-Line :

A command line typically displays three things :

i. Machine Name : Name of the computer.
ii. Current Working Directory : Current folder location.
iii. Prompt Symbol : Indicates the shell is ready for input.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/020-image-insert/linux-command-line-ui-example-id201110010510-img01.webp)

The prompt symbol depends on the user type and shell type :

i. Superuser (root): #
ii. Normal user : $ (sh, bash, ksh) and % (csh, zsh)

## Linux Directory Structure :

The Linux directory structure starts with the root (/) directory. Usually, there are around 10-20 directories under the root directory but the structure can differ by distribution.

Here are the major directories which you may often access when you use Linux :

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/linux-directory-structure-id201110010710.webp)

Files stored inside these directories are either human-readable text or binary data :

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/020-image-insert/text-file-and-binary-file-id201110010710-img01.webp)

## Current Working Directory :

Current Working Directory (CWD) is the location where you are on your command-line-operated computer. It is shown in the command line, usually just before the prompt symbol.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/current-working-directory-id201110010610.webp)

## Path Types :

There are two approaches to writing a file path – absolute path and relative path.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/absolute-path-and-relative-path-linux-os-id201110010810.webp)

### Absolute Path :

It is also known as full path that specifies the location of a file or directory starting from the root directory. Works regardless of the location of the current working directory.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/020-image-insert/absolute-path-and-relative-path-id201110010810-img01.webp)

### Relative Path :

The relative path is a path specifying the location of a file or directory starting from the current working directory.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/020-image-insert/relative-path-to-an-ancestor-and-a-descendant-directory-or-file-id201110010810-img02.webp)

#### Symbols :

You need to use two symbols to describe the relative path :

✳ Dot (.) : Represents the current directory.
✳ Double Dot (..) : Represents the parent directory.

#### Relative Path to a Descendant Directory or File :

To point to a descendant directory or file you just need to specify the directory or file path by listing its names from the current directory downward.

#### Relative Path to a Ancestor Directory or File :

To point to an ancestor directory or file, use (..) to move one directory level up. Repeat it (../../../) to move multiple levels up, then specify the path to the target file or directory.

## Command Syntax :

Standard Linux command syntax has three elements separated by a blank space :

i. Command : Specifies the action to perform (e.g., cat, ls, cp).
ii. Arguments : Specify the files, directories or objects on which the command operates.
iii. Options : Modify or extend a command's functionality (e.g., -l, -n, -a).

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/linux-command-syntax-id201110010910.webp)

## Special Characters :

Special Characters are characters with special meanings in Bash that can affect how commands are interpreted.

Some commonly used special characters in Bash are :

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/special-characters-and-escape-character-id201110011010.webp)

#### Escape Character ( \ ) :

A backslash is used to remove the special meaning of a character next to it so it is treated literally.

Here, the backslash (`\`) prevents `'` from acting as a special character.

# Standard Commands

This chapter covers the commands you use every day to navigate the filesystem, create and manage files, inspect content, search data and match patterns. The examples use the practice tree created by the setup (`Public/`, `Datasets/`, `Pictures/`) and a small sandbox folder, `Public/Project`, so every command can be run one after another without touching important files.

> Note : Run the commands in this book in the order shown. To start over later, delete the sandbox folder first (`rm -rf ~/Public/Project`); the rest of the practice tree is restored by `cleanup.sh` + `init.sh`.

## Navigation & Inspection :

The below commands are used to navigate the Linux filesystem, identify your current location, and inspect files and directories.

### pwd :

The pwd command displays the full absolute path of your current working directory. No argument or option is required for this command.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/pwd-print-working-directory-id201110020210.webp)

#### pwd

Running `pwd` prints the absolute path of the directory you are currently in.

```
┌──(kali㉿kali)-[~]
└─$ pwd
/home/kali
```

### ls :

The ls command is used to list the files and folders of a directory. It helps inspect directory contents, hidden files, permissions, ownership, file sizes, and modification timestamps.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/ls-list-contents-of-directory-id201110020410.webp)

#### ls

Running ls without providing a path lists the contents of your current directory.

```
┌──(kali㉿kali)-[~]
└─$ ls
build.sh    cleanup.sh	 Datasets  Documents  Music	Public
bundle.tar  config.json  Desktop   Downloads  Pictures	Videos
```

#### ls [ file & directory path(s) ]

Displays specified file names if it exists and also lists contents of multiple directories in a single command.

```
┌──(kali㉿kali)-[~]
└─$ ls bundle.tar Datasets/ config.json Public/Calcify/
bundle.tar  config.json

Datasets/:
bike.json  car.csv  link.txt

Public/Calcify/:
Backend  Frontend  monitor.sh  package.json
```

#### ls -lah [ directory path(s) ]

A combined flag that displays detailed information about the files and folders of the specified directory paths.

✳ -l : lists directory contents in long table format with permissions, owner, size, date etc.
✳ -a : lists directory contents including hidden files starting with dot(.).
✳ -h : shows file sizes in human-readable units (KB, MB, GB) when used with -l.

```
┌──(kali㉿kali)-[~]
└─$ ls -lah Public/Calcify/
total 32K
drwxr-xr-x 5 kali kali 4.0K Dec  8 14:09 .
drwxr-xr-x 6 kali kali 4.0K Dec  8 14:09 ..
drwxr-xr-x 2 kali kali 4.0K Dec  4 14:50 Backend
drwxr-xr-x 2 kali kali 4.0K Dec  4 14:50 Frontend
drwxr-xr-x 8 kali kali 4.0K Dec  8 14:11 .git
-rw-r--r-- 1 kali kali   78 Dec  8 14:09 .htaccess
-rwxr-xr-x 1 kali kali  927 Dec  4 14:50 monitor.sh
-rw-r--r-- 1 kali kali  326 Dec  8 14:09 package.json
```

#### ls -ltr [ directory path(s) ]

Lists directory contents sorted by modification time.

✳ -t : sorts the output by modification time, showing the most recently modified files first.
✳ -r : reverses the order of the sorting, so the oldest files appear first.

```
┌──(kali㉿kali)-[~]
└─$ ls -ltr Public/
total 52
-rwxr-xr-x 1 kali kali 32441 Dec  4 14:50 kali.png
drwxr-xr-x 2 kali kali  4096 Dec  4 14:50 Icons
-rwxr-xr-x 1 kali kali  1330 Dec  4 14:50 ubuntu.svg
drwxr-xr-x 2 kali kali  4096 Dec  4 17:03 Scenery
drwxr-xr-x 5 kali kali  4096 Dec  8 14:09 Calcify
drwxr-xr-x 3 kali kali  4096 Dec  8 14:11 Seaborn
```

Note : There are also flags for sorting by size (-S), by extension (-X) etc. Use `man ls` to see them all.

### cd :

The cd command changes the current working directory using absolute or relative paths.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/cd-change-directory-id201110020310.webp)

#### Directory Symbols

These are some special characters that are predefined to represent certain directories :

| Symbol | Meaning |
| --- | --- |
| `/` | Root directory |
| `.` | Current (working) directory |
| `..` | Parent directory |
| `~` | Home directory of the current user |
| `-` | Previous working directory |

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/020-image-insert/linux-special-characters-to-specify-directories-id201110020310-img01.webp)

#### cd

Running cd without an argument also takes you to the home directory. It's same as `cd ~`.

#### cd [ directory path ]

Changes the current working directory to the specified directory path. The path can be relative (built from the current directory using `.`, `..` and child names) or absolute (starting from `/`).

```
┌──(kali㉿kali)-[~]
└─$ cd ../../etc/
┌──(kali㉿kali)-[/etc]
└─$ pwd
/etc
┌──(kali㉿kali)-[/etc]
└─$ cd /home/kali/Public/
┌──(kali㉿kali)-[~/Public]
└─$ cd
┌──(kali㉿kali)-[~]
└─$ cd Public
┌──(kali㉿kali)-[~/Public]
└─$ cd Seaborn/Plots
┌──(kali㉿kali)-[~/Public/Seaborn/Plots]
└─$ cd ..
┌──(kali㉿kali)-[~/Public/Seaborn]
└─$ cd ../..
┌──(kali㉿kali)-[~]
└─$ cd /home/kali/Public
┌──(kali㉿kali)-[~/Public]
└─$ cd /etc
┌──(kali㉿kali)-[/etc]
└─$ cd -
/home/kali/Public
```

## File & Directory Creation :

These commands are used to create files and directories for organizing data, storing scripts, and setting up projects.

### mkdir :

The mkdir command creates new directories at specified location using absolute or relative paths.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/mkdir-make-directory-id201110020510.webp)

#### mkdir [ directory path(s) ]

Creates one or more new directories at the specified paths.

```
┌──(kali㉿kali)-[~/Public]
└─$ mkdir Project
┌──(kali㉿kali)-[~/Public]
└─$ ls
Calcify  Icons	kali.png  Project  Scenery  Seaborn  ubuntu.svg
```

#### mkdir -p [ directory path(s) ]

Creates nested directory structures and shows a message for each one created.

✳ -p : creates parent directories as needed, no error if they already exist.
✳ -v : verbose, prints what gets created in the terminal.
✳ { } : generates multiple directory paths at once to create several folders simultaneously.

```
┌──(kali㉿kali)-[~/Public]
└─$ mkdir -pv Project/Assets/{Images,Docs}
mkdir: created directory 'Project/Assets'
mkdir: created directory 'Project/Assets/Images'
mkdir: created directory 'Project/Assets/Docs'
```

#### mkdir -m [ directory path(s) ]

Creates directories with specified permissions (mode) from the beginning.

```
┌──(kali㉿kali)-[~/Public]
└─$ mkdir -m 700 -v Project/Private
mkdir: created directory 'Project/Private'
```

### touch :

The touch command is used to create empty files and modify the timestamps of existing files.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/touch-create-file-id201110020710.webp)

#### touch [ file path(s) ]

Creates one or more empty files at the specified paths. If the file already exists, it updates its access and modification timestamps without changing the content.

```
┌──(kali㉿kali)-[~/Public]
└─$ touch Project/notes.txt Project/todo.txt
┌──(kali㉿kali)-[~/Public]
└─$ ls -l Project
total 8
drwxrwxr-x 4 kali kali 4096 Dec 14 10:10 Assets
-rw-rw-r-- 1 kali kali    0 Dec 14 10:10 notes.txt
drwx------ 2 kali kali 4096 Dec 14 10:10 Private
-rw-rw-r-- 1 kali kali    0 Dec 14 10:10 todo.txt
```

#### touch -d [ yy-mm-dd ] [ file path ]

Sets a file's access as well as modification timestamps to a specified date and time. Combine with -m to update only the modification time, or -a to update only the access time.

```
┌──(kali㉿kali)-[~/Public]
└─$ touch -d "2024-01-15 10:30" Project/notes.txt
┌──(kali㉿kali)-[~/Public]
└─$ ls -l Project/notes.txt
-rw-rw-r-- 1 kali kali 0 Jan 15  2024 Project/notes.txt
```

#### touch -r [ reference file ] [ file path ]

Sets the target file's timestamps to match those of a reference file.

```
┌──(kali㉿kali)-[~/Public]
└─$ touch -r Project/notes.txt Project/todo.txt
┌──(kali㉿kali)-[~/Public]
└─$ ls -l Project/notes.txt Project/todo.txt
-rw-rw-r-- 1 kali kali 0 Jan 15  2024 Project/notes.txt
-rw-rw-r-- 1 kali kali 0 Jan 15  2024 Project/todo.txt
```

## File & Directory Management :

This section covers commands for copying, moving, renaming, and deleting files and directories.

### cp :

The cp command is used to copy files and folders from a source location to a destination. It supports copying individual files, multiple files, and entire directory structures.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/cp-copy-file-and-directory-id201110021010.webp)

#### cp [ source path(s) ] [ destination path ]

Copies files or directories from the source path to the destination path. The `-v` (verbose) flag prints each copy, and `{ }` lets you pass several source names at once.

```
┌──(kali㉿kali)-[~/Public]
└─$ cp -v Icons/{gitlab.svg,docker.svg} Project/
'Icons/gitlab.svg' -> 'Project/gitlab.svg'
'Icons/docker.svg' -> 'Project/docker.svg'
```

#### cp [ source path ] [ destination path/new name ]

Copies a file to a destination and renames it in one step.

```
┌──(kali㉿kali)-[~/Public]
└─$ cp -v kali.png Project/logo.png
'kali.png' -> 'Project/logo.png'
```

#### cp -p [ source path(s) ] [ destination path ]

Copies files while preserving their attributes such as ownership, permissions, and timestamps.

```
┌──(kali㉿kali)-[~/Public]
└─$ cp -vp Project/notes.txt Project/Assets/notes.txt
'Project/notes.txt' -> 'Project/Assets/notes.txt'
┌──(kali㉿kali)-[~/Public]
└─$ ls -l Project/Assets
total 8
drwxrwxr-x 2 kali kali 4096 Dec 14 10:10 Docs
drwxrwxr-x 2 kali kali 4096 Dec 14 10:10 Images
-rw-rw-r-- 1 kali kali    0 Jan 15  2024 notes.txt
```

#### cp -i [ source path(s) ] [ destination path ]

Prompts for confirmation before overwriting if the file already exists in the destination.

```
┌──(kali㉿kali)-[~/Public]
└─$ cp -vi Project/notes.txt Project/Assets/notes.txt
cp: overwrite 'Project/Assets/notes.txt'? y
'Project/notes.txt' -> 'Project/Assets/notes.txt'
```

#### cp -r [ source directory ] [ destination path ]

Recursively copies a directory and all of its contents to the destination.

```
┌──(kali㉿kali)-[~/Public]
└─$ cp -vr Project/Assets Project/AssetsCopy
'Project/Assets' -> 'Project/AssetsCopy'
'Project/Assets/Images' -> 'Project/AssetsCopy/Images'
'Project/Assets/Docs' -> 'Project/AssetsCopy/Docs'
'Project/Assets/notes.txt' -> 'Project/AssetsCopy/notes.txt'
```

#### rsync -av --dry-run [ source path(s) ] [ destination path ]

Performs a dry run of the entire copy operation, showing what would be transferred without actually copying anything.

✳ -a : archive mode, preserves attributes, timestamps and enables recursive copying.
✳ --dry-run : simulates the operation without making any changes to the filesystem.

```
┌──(kali㉿kali)-[~/Public]
└─$ rsync -av --dry-run Icons/ansible.svg Project/
sending incremental file list
ansible.svg

sent 65 bytes  received 19 bytes  168.00 bytes/sec
total size is 377  speedup is 4.49 (DRY RUN)
```

Note : Unlike cp, in rsync a trailing / on the source folder copies only its contents; without /, it copies the folder itself and its contents.

### mv :

The mv command is used to move files and directories to different locations or rename them.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/mv-move-file-and-directory-id201110020910.webp)

Depending on whether the destination already exists, the same command either moves a file or renames it.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/020-image-insert/mv-command-changing-a-file-name-id201110020910-img01.webp)

When the destination is an existing directory, the file is moved inside it and keeps its name.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/020-image-insert/mv-command-moving-a-file-id201110020910-img02.webp)

#### mv -vi [ file or directory path(s) ] [ destination path ]

Moves files or folders to the given destination, asks before overwriting existing ones, and moves whole folders recursively by default without -r.

```
┌──(kali㉿kali)-[~/Public]
└─$ mv -v Project/todo.txt Project/Assets/
renamed 'Project/todo.txt' -> 'Project/Assets/todo.txt'
┌──(kali㉿kali)-[~/Public]
└─$ ls Project
Assets	AssetsCopy  docker.svg	gitlab.svg  logo.png  notes.txt  Private
┌──(kali㉿kali)-[~/Public]
└─$ mv -vi Project/notes.txt Project/Assets/notes.txt
mv: overwrite 'Project/Assets/notes.txt'? y
renamed 'Project/notes.txt' -> 'Project/Assets/notes.txt'
```

#### mv [ source path ] [ destination path/new name ]

Renames a file or folder in place or moves it first to the destination directory, and then renames it.

```
┌──(kali㉿kali)-[~/Public]
└─$ mv -v Project/Assets/todo.txt Project/Assets/todo_final.txt
renamed 'Project/Assets/todo.txt' -> 'Project/Assets/todo_final.txt'
┌──(kali㉿kali)-[~/Public]
└─$ ls -l Project/Assets
total 8
drwxrwxr-x 2 kali kali 4096 Dec 14 10:10 Docs
drwxrwxr-x 2 kali kali 4096 Dec 14 10:10 Images
-rw-rw-r-- 1 kali kali    0 Jan 15  2024 notes.txt
-rw-rw-r-- 1 kali kali    0 Jan 15  2024 todo_final.txt
```

## File & Directory Deletion :

These commands help to remove useless files and directories to free up space, clean up temporary data, and organize your workspace.

### rm :

The rm command is used to delete files and directories.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/rm-remove-file-id201110020810.webp)

#### rm [ file path(s) ]

Deletes one or more files. The `-v` (verbose) flag prints every file as it is removed.

```
┌──(kali㉿kali)-[~/Public]
└─$ rm -v Project/Assets/todo_final.txt
removed 'Project/Assets/todo_final.txt'
┌──(kali㉿kali)-[~/Public]
└─$ ls Project/Assets
Docs
Images
notes.txt
```

#### rm -r [ directory path(s) ]

Recursively deletes a directory and everything inside it. Use it for non-empty directories.

```
┌──(kali㉿kali)-[~/Public]
└─$ rm -vr Project/AssetsCopy
removed 'Project/AssetsCopy/notes.txt'
removed directory 'Project/AssetsCopy/Docs'
removed directory 'Project/AssetsCopy/Images'
removed directory 'Project/AssetsCopy'
┌──(kali㉿kali)-[~/Public]
└─$ ls Project
Assets	docker.svg  gitlab.svg	logo.png  Private
```

Note : Unlike deleting to the Trash, files removed with `rm` are not recoverable, so check the path before pressing Enter.

### rmdir :

The rmdir command removes an empty directory.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/rmdir-remove-directory-id201110020610.webp)

#### rmdir [ directory path(s) ]

Deletes one or more empty directories. `-v` prints a message for each directory removed.

```
┌──(kali㉿kali)-[~/Public]
└─$ rmdir -v Project/Private
rmdir: removing directory, 'Project/Private'
```

#### rmdir on a non-empty directory

`rmdir` refuses to remove a directory that still contains files or folders. In that case use `rm -r` instead.

```
┌──(kali㉿kali)-[~/Public]
└─$ rmdir Project/Assets
rmdir: failed to remove 'Project/Assets': Directory not empty
```

## File Inspection :

These commands help view and examine file contents, including system configurations, logs, and other important information.

First, create a small sample file that the rest of this section inspects. The `>` symbol is standard output redirection, which is covered fully in Chapter 3.

```
┌──(kali㉿kali)-[~/Public]
└─$ cat > Project/hosts.txt <<'EOF'
web01   10.0.0.11   online
web02   10.0.0.12   offline
db01    10.0.0.21   online
db02    10.0.0.22   online
cache01 10.0.0.31   offline
EOF
```

### cat :

The cat command is used to display the contents of a file without opening it.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/cat-display-file-content-id201110021110.webp)

#### cat [ file path(s) ]

Displays the whole content of one or more files.

```
┌──(kali㉿kali)-[~/Public]
└─$ cat Project/hosts.txt
web01   10.0.0.11   online
web02   10.0.0.12   offline
db01    10.0.0.21   online
db02    10.0.0.22   online
cache01 10.0.0.31   offline
```

#### cat -n [ file path(s) ]

Prints the contents with a line number in front of every line.

```
┌──(kali㉿kali)-[~/Public]
└─$ cat -n Project/hosts.txt
     1	web01   10.0.0.11   online
     2	web02   10.0.0.12   offline
     3	db01    10.0.0.21   online
     4	db02    10.0.0.22   online
     5	cache01 10.0.0.31   offline
```

### less :

The less command displays a file one page at a time. It is the preferred viewer for long files because it does not scroll the whole file past the screen.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/less-display-content-with-pager-id201110050310.webp)

#### less [ file path(s) ]

```
┌──(kali㉿kali)-[~/Public]
└─$ less Project/hosts.txt
```

Inside less : press Space to go forward one page, b to go back, /word to search, and q to quit. Nothing is printed to the terminal because less takes over the screen.

### head :

The head command prints the first lines of a file.

#### head -n [ count ] [ file path(s) ]

Shows the first 2 lines of the file (the default is 10).

```
┌──(kali㉿kali)-[~/Public]
└─$ head -n 2 Project/hosts.txt
web01   10.0.0.11   online
web02   10.0.0.12   offline
```

### tail :

The tail command prints the last lines of a file.

#### tail -n [ count ] [ file path(s) ]

Shows the last 2 lines of the file (the default is 10).

```
┌──(kali㉿kali)-[~/Public]
└─$ tail -n 2 Project/hosts.txt
db02    10.0.0.22   online
cache01 10.0.0.31   offline
```

### wc :

The wc command counts lines, words and bytes of a file.

#### wc -l [ file path(s) ]

Counts only the number of lines.

```
┌──(kali㉿kali)-[~/Public]
└─$ wc -l Project/hosts.txt
5 Project/hosts.txt
```

### stat :

The stat command prints all metadata about a file, such as size, permissions, inode and timestamps.

#### stat [ file path(s) ]

Shows the complete status of the file.

```
┌──(kali㉿kali)-[~/Public]
└─$ stat Project/hosts.txt
  File: Project/hosts.txt
  Size: 137       	Blocks: 8          IO Block: 4096   regular file
Device: 254,1	Inode: 2105630     Links: 1
Access: (0664/-rw-rw-r--)  Uid: ( 1000/    kali)   Gid: ( 1000/    kali)
Access: 2026-12-14 10:10:23.566485845 -0500
Modify: 2026-12-14 10:10:23.564458601 -0500
Change: 2026-12-14 10:10:23.564458601 -0500
 Birth: 2026-12-14 10:10:23.560086022 -0500
```

### file :

The file command tells you what kind of data a file contains.

#### file [ file path(s) ]

Identifies each file as text, PNG image, JPEG image and so on.

```
┌──(kali㉿kali)-[~/Public]
└─$ file Project/hosts.txt kali.png
Project/hosts.txt: ASCII text
kali.png:          PNG image data, 512 x 512, 8-bit colormap, non-interlaced
```

## Searching & Filtering :

The following commands help locate files and extract specific information from files, which is particularly useful during security investigations.

### grep :

The grep (Global Regular Expression Print) command searches for a string or pattern in files and prints the matching lines.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/grep-global-regular-expression-print-id201110021310.webp)

#### grep [ pattern ] [ file path(s) ]

Prints every line that contains the given string.

```
┌──(kali㉿kali)-[~/Public]
└─$ grep online Project/hosts.txt
web01   10.0.0.11   online
db01    10.0.0.21   online
db02    10.0.0.22   online
```

#### grep -n [ pattern ] [ file path(s) ]

Adds the line number to each matching line.

```
┌──(kali㉿kali)-[~/Public]
└─$ grep -n online Project/hosts.txt
1:web01   10.0.0.11   online
3:db01    10.0.0.21   online
4:db02    10.0.0.22   online
```

#### grep -v [ pattern ] [ file path(s) ]

Inverts the match and prints the lines that do not contain the string.

```
┌──(kali㉿kali)-[~/Public]
└─$ grep -v online Project/hosts.txt
web02   10.0.0.12   offline
cache01 10.0.0.31   offline
```

#### grep -c [ pattern ] [ file path(s) ]

Counts the matching lines instead of printing them.

```
┌──(kali㉿kali)-[~/Public]
└─$ grep -c online Project/hosts.txt
3
```

#### grep -i [ pattern ] [ file path(s) ]

Ignores upper and lower case while matching.

```
┌──(kali㉿kali)-[~/Public]
└─$ grep -i ONLINE Project/hosts.txt
web01   10.0.0.11   online
db01    10.0.0.21   online
db02    10.0.0.22   online
```

#### grep -rl [ pattern ] [ directory path ]

Searches recursively through a directory and lists the files that contain the pattern (`-l` prints file names only).

```
┌──(kali㉿kali)-[~/Public]
└─$ grep -rl calcify Calcify/Frontend
Calcify/Frontend/style.css
Calcify/Frontend/script.js
```

### sort :

The sort command sorts the lines of a file.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/sort-sort-file-contents-id201110021210.webp)

#### sort [ file path ]

Sorts the lines in ascending order.

```
┌──(kali㉿kali)-[~/Public]
└─$ sort Project/hosts.txt
cache01 10.0.0.31   offline
db01    10.0.0.21   online
db02    10.0.0.22   online
web01   10.0.0.11   online
web02   10.0.0.12   offline
```

#### sort -r [ file path ]

Sorts the lines in reverse (descending) order.

```
┌──(kali㉿kali)-[~/Public]
└─$ sort -r Project/hosts.txt
web02   10.0.0.12   offline
web01   10.0.0.11   online
db02    10.0.0.22   online
db01    10.0.0.21   online
cache01 10.0.0.31   offline
```

Note : Redirecting the sorted output into the same file erases the file. Always send it to a new file or a temporary one.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/020-image-insert/sorting-in-the-same-file-erases-the-content-of-the-file-id201110021210-img01.webp)

### find :

The find command locates files and directories under a given path.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/find-find-file-and-directory-id201110021510.webp)

#### find [ path ] -name [ pattern ]

Finds files or directories by name. Wildcards can be used inside the pattern.

```
┌──(kali㉿kali)-[~/Public]
└─$ find . -name '*.jpg'
./Scenery/mountain.jpg
./Scenery/desert.jpg
./Scenery/beach.jpg
./Scenery/forest.jpg
```

#### find [ path ] -type [ type ]

Finds entries by type : `f` for a regular file, `d` for a directory, `l` for a symbolic link.

```
┌──(kali㉿kali)-[~/Public]
└─$ find Project -maxdepth 1 -type f
Project/logo.png
Project/hosts.txt
Project/docker.svg
Project/gitlab.svg
```

#### find [ path ] -size [ size ]

Finds files by size. `+500k` means larger than 500 KB, `-500k` smaller than 500 KB, and `500k` exactly that size.

```
┌──(kali㉿kali)-[~/Public]
└─$ find . -size +500k
./Seaborn/Plots/pairplot.png
./Scenery/mountain.jpg
./Scenery/forest.jpg
```

### locate :

The locate command finds files by searching a pre-built database instead of walking the disk, so it is much faster than find but can miss very recent files until the database is refreshed (`sudo updatedb`).

#### locate [ pattern ]

```
┌──(kali㉿kali)-[~/Public]
└─$ locate -n 4 package.json
/home/kali/Public/Calcify/package.json
/opt/OpenCode/resources/app.asar.unpacked/node_modules/@lydell/node-pty-linux-x64/package.json
/opt/OpenCode/resources/app.asar.unpacked/node_modules/@yuuang/ffi-rs-linux-x64-gnu/package.json
/opt/OpenCode/resources/app.asar.unpacked/node_modules/ffi-rs/package.json
```

## Pattern Matching :

This section introduces wildcards and regular expressions for matching filenames and identifying specific text patterns.

### Wildcards :

A wildcard is a symbol that stands for other characters. The shell expands it before the command runs.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/wildcard-id201110021610.webp)

| Wildcard | Matches |
| --- | --- |
| `*` | Any number of characters, including none |
| `?` | Exactly one character |
| `[abc]` | One character from the set `a`, `b` or `c` |
| `[a-z]` | One character in the range `a` to `z` |
| `[!abc]` | One character not in the set |
| `{a,b}` | Expands to each listed value (brace expansion) |

#### * (asterisk)

Matches any string, so `*.svg` selects every SVG file in a directory.

```
┌──(kali㉿kali)-[~/Public]
└─$ ls Icons/*.svg
Icons/ansible.svg
Icons/docker.svg
Icons/gitlab.svg
Icons/jenkins.svg
```

#### ? (question mark)

Matches exactly one character, so `?????.jpg` selects the JPEG file whose name is exactly five characters long.

```
┌──(kali㉿kali)-[~/Public]
└─$ ls Scenery/?????.jpg
Scenery/beach.jpg
```

#### [ ] (brackets)

Matches one character from the given set, so `[dg]*.svg` selects files that start with `d` or `g`.

```
┌──(kali㉿kali)-[~/Public]
└─$ ls Icons/[dg]*.svg
Icons/docker.svg
Icons/gitlab.svg
```

#### { } (brace expansion)

Brace expansion generates several words from one pattern, so `{docker,gitlab}.svg` becomes `docker.svg gitlab.svg`.

```
┌──(kali㉿kali)-[~/Public]
└─$ ls Icons/{docker,gitlab}.svg
Icons/docker.svg
Icons/gitlab.svg
```

### Regular Expressions :

A regular expression (regex) is a pattern that describes a set of strings. `grep` uses regex to make searches precise.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/regular-expression-id201110021410.webp)

| Meta-character | Meaning |
| --- | --- |
| `^` | Start of the line |
| `$` | End of the line |
| `.` | Any single character |
| `*` | Zero or more of the previous character |
| `[ ]` | Any one character inside the brackets |
| `[^ ]` | Any one character not inside the brackets |
| `\` | Treat the next character literally |

#### ^ (begin with)

Matches lines that start with the given text.

```
┌──(kali㉿kali)-[~/Public]
└─$ grep '^db' Project/hosts.txt
db01    10.0.0.21   online
db02    10.0.0.22   online
```

#### $ (end with)

Matches lines that end with the given text.

```
┌──(kali㉿kali)-[~/Public]
└─$ grep 'offline$' Project/hosts.txt
web02   10.0.0.12   offline
cache01 10.0.0.31   offline
```

#### [ ] (character class)

Matches a single character from a set or range.

```
┌──(kali㉿kali)-[~/Public]
└─$ grep 'db0[12]' Project/hosts.txt
db01    10.0.0.21   online
db02    10.0.0.22   online
```

## File Linking :

These commands explain how to create and manage hard links and symbolic links to access files and directories through different paths.

### ln :

The ln command creates links to files or directories. There are two types : a symbolic link (shortcut) and a hard link (another name for the same data).

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/ln-create-link-to-file-and-directory-id201110021710.webp)

#### ln -s [ target ] [ link name ]

Creates a symbolic link. It points to the target by name, so it breaks if the target is deleted.

```
┌──(kali㉿kali)-[~/Public]
└─$ cd Project
┌──(kali㉿kali)-[~/Public/Project]
└─$ ln -s hosts.txt hosts_link
┌──(kali㉿kali)-[~/Public/Project]
└─$ ls -l hosts_link
lrwxrwxrwx 1 kali kali 9 Dec 14 10:10 hosts_link -> hosts.txt
```

A symbolic link can also point to a directory. `readlink` shows the target that the link stores :

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ ln -s Assets alink
┌──(kali㉿kali)-[~/Public/Project]
└─$ ls -l alink
lrwxrwxrwx 1 kali kali 6 Dec 14 10:10 alink -> Assets
┌──(kali㉿kali)-[~/Public/Project]
└─$ readlink alink
Assets
```

A relative target such as `Assets` keeps working if you move the whole folder; an absolute target stays fixed to one path.

#### ln [ target ] [ link name ]

Creates a hard link. An **inode** is the internal record where the file's data lives. Both names point to the same inode, so deleting one name does not remove the content.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ ln hosts.txt hosts_hard
┌──(kali㉿kali)-[~/Public/Project]
└─$ ls -l hosts.txt hosts_hard
-rw-rw-r-- 2 kali kali 137 Dec 14 10:10 hosts_hard
-rw-rw-r-- 2 kali kali 137 Dec 14 10:10 hosts.txt
┌──(kali㉿kali)-[~/Public/Project]
└─$ ls -li hosts.txt hosts_hard
2105630 -rw-rw-r-- 2 kali kali 137 Dec 14 10:10 hosts_hard
2105630 -rw-rw-r-- 2 kali kali 137 Dec 14 10:10 hosts.txt
```

#### Hard link limits and link behaviour

A hard link cannot be created for a directory. When the original name is deleted, a symbolic link becomes broken while a hard link still returns the content.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ ln Assets harddir
ln: Assets: hard link not allowed for directory
┌──(kali㉿kali)-[~/Public/Project]
└─$ rm -v hosts.txt
removed 'hosts.txt'
┌──(kali㉿kali)-[~/Public/Project]
└─$ cat hosts_link
cat: hosts_link: No such file or directory
┌──(kali㉿kali)-[~/Public/Project]
└─$ cat hosts_hard
web01   10.0.0.11   online
web02   10.0.0.12   offline
db01    10.0.0.21   online
db02    10.0.0.22   online
cache01 10.0.0.31   offline
```

## Shell Shortcuts & Filename Rules :

### Shell shortcuts (bash / zsh)

These keys work while typing a command and save a lot of time :

| Shortcut | Action |
| --- | --- |
| `Tab` | Auto-complete a command or file name |
| `↑` / `↓` | Scroll back / forward through history |
| `Ctrl+A` | Jump to the start of the line |
| `Ctrl+E` | Jump to the end of the line |
| `Ctrl+K` | Delete from the cursor to the end |
| `Ctrl+W` | Delete the previous word |
| `Ctrl+Y` | Paste the last deleted text |
| `Ctrl+L` | Clear the screen |
| `Ctrl+R` | Search previous commands |
| `Ctrl+C` | Kill the running command |

### Filename conventions

A directory is just a special kind of file, so the same naming rules apply to both.

✳ Use letters, digits, `_` (underscore), `.` (dot) and `-` (dash).
✳ Avoid special characters such as `/ * & %` and avoid spaces.
✳ Start names with a lower-case letter and use an extension to describe the content (`.txt`, `.sh`, `.png`).

## Text Editors (Vim & Nano)

You will often need to edit a file on a server that has no graphical interface. Two terminal editors cover almost every case : Vim (powerful, modal) and Nano (simple, always-available).

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/chapter-3-vim-editor-id201110030010.webp)

### Vim

Vim has modes. You start in Normal mode (keys are commands), press `i` to type in Insert mode, and `Esc` to return to Normal mode. Type `:w` to save, `:q` to quit, `:wq` to save and quit.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/normal-insert-and-visual-mode-id201110030210.webp)

| Task | Keys (Normal mode) |
| --- | --- |
| Move cursor | `h` `j` `k` `l` or arrow keys |
| Go to line start / end | `0` / `$` |
| Insert before / after cursor | `i` / `a` |
| Delete a line | `dd` |
| Copy / paste a line | `yy` / `p` |
| Undo / redo | `u` / `Ctrl+R` |
| Search | `/word` then `n` |
| Select text (Visual mode) | `v`, move, then `y` (copy) or `d` (cut) |
| Replace text | `:s/old/new/g` (one line) or `:%s/old/new/g` (whole file) |
| Go to a line | `:42` or `42G` |
| Save / quit | `:w` / `:q` / `:wq` |

#### Launching Vim

`vim filename` opens (or creates) a file. The version check confirms it is installed.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ vim --version | head -n 1
VIM - Vi IMproved 9.2 (2026 Feb 14, compiled Jul 27 2026 10:11:19)
```

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/what-is-vim-and-how-to-launch-it-id201110030110.webp)

#### Scripting an edit

You can also run Vim commands straight from the shell, which is useful in scripts. This example writes one line and quits, then `cat` shows the result.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ vim -es -c 'normal! iHello from Vim' -c 'wq' vimfile.txt
┌──(kali㉿kali)-[~/Public/Project]
└─$ cat vimfile.txt
Hello from Vim
```

#### Search and replace

Vim can replace text with the `:s` command. `%` means the whole file and `g` means every match on a line. This example replaces World with Vim :

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ cat > edit.txt <<'EOF'
Hello World
World peace
EOF
┌──(kali㉿kali)-[~/Public/Project]
└─$ vim -es -c '%s/World/Vim/g' -c 'wq' edit.txt
┌──(kali㉿kali)-[~/Public/Project]
└─$ cat edit.txt
Hello Vim
Vim peace
```

### Nano

Nano shows its shortcuts at the bottom of the screen, which makes it the easiest editor for beginners.

| Task | Keys |
| --- | --- |
| Save (write out) | `Ctrl+O`, then Enter |
| Exit | `Ctrl+X` |
| Search | `Ctrl+W` |
| Cut / paste a line | `Ctrl+K` / `Ctrl+U` |

#### Launching Nano

`nano filename` opens the file; `Ctrl+O` saves and `Ctrl+X` quits.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ nano --version | head -n 1
 GNU nano, version 9.3
```

# Redirection, Pipes & Filters

Every command has three standard streams : standard input (STDIN, usually the keyboard), standard output (STDOUT, usually the terminal) and standard error (STDERR, usually the terminal). Redirection and pipes let you connect these streams in different ways, so one command's output can become another command's input.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/standard-input-output-and-redirection-id201110050110.webp)

## Output redirection (> and >>)

### > : write output to a file

`>` sends STDOUT to a file. If the file exists it is overwritten; if not, it is created.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ echo "Hello Linux"
Hello Linux
┌──(kali㉿kali)-[~/Public/Project]
└─$ echo "Hello Linux" > greet.txt
┌──(kali㉿kali)-[~/Public/Project]
└─$ cat greet.txt
Hello Linux
```

Appending with `>>` adds to the end instead of replacing the file.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ echo "Welcome aboard" >> greet.txt
┌──(kali㉿kali)-[~/Public/Project]
└─$ cat greet.txt
Hello Linux
Welcome aboard
```

#### Overwriting an existing file

Running `>` again on the same file throws away the old content.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ echo "Overwritten" > greet.txt
┌──(kali㉿kali)-[~/Public/Project]
└─$ cat greet.txt
Overwritten
```

## Error redirection (2>)

`2>` sends only STDERR to a file, so error messages no longer clutter the screen.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ ls missing 2> error.log
┌──(kali㉿kali)-[~/Public/Project]
└─$ cat error.log
ls: cannot access 'missing': No such file or directory
```

To capture STDOUT and STDERR together, use `2>&1` (send STDERR to wherever STDOUT points).

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ ls missing > out.log 2>&1
┌──(kali㉿kali)-[~/Public/Project]
└─$ cat out.log
ls: cannot access 'missing': No such file or directory
```

## Input redirection (<)

`<` feeds a file into STDIN instead of the keyboard. First create two short lists and join them with `cat`.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ cat > fruits.txt <<'EOF'
apple
banana
cherry
EOF
┌──(kali㉿kali)-[~/Public/Project]
└─$ cat > veggies.txt <<'EOF'
carrot
beetroot
pea
EOF
┌──(kali㉿kali)-[~/Public/Project]
└─$ cat fruits.txt veggies.txt > market.txt
┌──(kali㉿kali)-[~/Public/Project]
└─$ cat market.txt
apple
banana
cherry
carrot
beetroot
pea
```

Now sort the combined list by reading it from the file.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ sort < market.txt
apple
banana
beetroot
carrot
cherry
pea
```

## Pipes (|)

The pipe `|` connects the STDOUT of one command directly to the STDIN of the next, with no temporary file.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/pipe-combine-commands-id201110050210.webp)

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ cat market.txt | sort
apple
banana
beetroot
carrot
cherry
pea
```

Pipes make counting and filtering easy. For example, count logged-in sessions :

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ who | wc -l
1
```

### Building a pipeline step by step

Each stage does one job : `cut` takes a column, `sort -u` removes duplicates, `head` limits the output.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ cut -d, -f4 ../../Datasets/car.csv | sort -u | head -n 5
ACURA
ALFA ROMEO
ASTON MARTIN
AUDI
BENTLEY
```

## Useful filters : tr, uniq and tee

### tr : translate characters

`tr` replaces or deletes characters. Here a colon-separated string is turned into separate lines.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/tr-replace-characters-id201110050410.webp)

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ echo "a:b:c:d" | tr ':' '\n'
a
b
c
d
```

### uniq : remove repeated lines

`uniq` collapses adjacent duplicate lines, usually after `sort`. `-c` also counts them.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/uniq-extract-unique-data-lines-id201110050610.webp)

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ cat > dups.txt <<'EOF'
apple
apple
banana
cherry
cherry
EOF
┌──(kali㉿kali)-[~/Public/Project]
└─$ sort dups.txt | uniq -c
      2 apple
      1 banana
      2 cherry
```

### tee : write to a file and the screen

`tee` copies its input to both STDOUT and a file, which is handy in the middle of a pipeline.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ echo "keep this" | tee note.txt
keep this
┌──(kali㉿kali)-[~/Public/Project]
└─$ cat note.txt
keep this
```

### wc : count

`wc -l` counts the lines in the merged list.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ wc -l market.txt
6 market.txt
```

# Package Management

A package manager installs, updates and removes software from trusted repositories (online package stores). Debian-based systems (Debian, Ubuntu, Kali, Mint) use `apt` and `dpkg`, while RPM-based systems (Fedora, CentOS, RHEL) use `dnf` or `yum`. This chapter focuses on the Debian family and also shows how to build a program from source.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/package-manager-command-id201110060510.webp)

## Identifying the system

### /etc/os-release

Every distribution records its name and version here.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ head -n 3 /etc/os-release
PRETTY_NAME="Kali GNU/Linux Rolling"
NAME="Kali GNU/Linux"
VERSION_ID="2026.4"
```

### apt-get --version

Shows the installed APT version.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ apt-get --version | head -n 1
apt 3.3.6 (amd64)
```

### Repository definitions

APT reads the list of trusted sources from `/etc/apt/sources.list` and `/etc/apt/sources.list.d/`.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ ls /etc/apt/sources.list.d/
kali.sources
```

## Querying packages

### List installed packages

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ apt list --installed 2>/dev/null | wc -l
2986
```

### Search for a package

`apt-cache search` looks through package names and descriptions.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ apt-cache search cowsay
cowsay - configurable talking cow
cowsay-off - configurable talking cow (offensive cows)
xcowsay - Graphical configurable talking cow
```

### Show package details

`apt-cache show` prints version, size, maintainer and dependencies.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ apt-cache show sl | head -n 6
Package: sl
Source: sl (5.02-1)
Version: 5.02-1+b1
Installed-Size: 60
Maintainer: Markus Frosch <lazyfrosch@debian.org>
Architecture: amd64
```

### Check a single installed package

`dpkg -l` shows whether a package is installed and its version (`ii` means installed).

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ dpkg -l nano | tail -n 1
ii  nano                                           9.3-1                                    amd64        small, friendly text editor inspired by Pico
```

### List the files a package installed

`dpkg -L` shows every path that belongs to a package.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ dpkg -L nano | head -n 5
/.
/etc
/etc/nanorc
/usr
/usr/bin
```

## Installing, upgrading and removing

The core commands are : `sudo apt update` (refresh the package lists), `sudo apt upgrade` (upgrade installed packages), `sudo apt install <pkg>` (install), `sudo apt remove <pkg>` (remove) and `sudo apt autoremove` (drop unused dependencies). Add `-s` to any of them to simulate first :

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ apt-get -s install sl 2>/dev/null | tail -n 6
Use 'apt autoremove' to remove them.
The following NEW packages will be installed:
  sl
0 upgraded, 1 newly installed, 0 to remove and 84 not upgraded.
Inst sl (5.02-1+b1 kali-rolling [amd64])
Conf sl (5.02-1+b1 kali-rolling [amd64])
```

Check how much an upgrade would change :

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ apt-get -s upgrade 2>/dev/null | tail -n 2
  wireshark-common
0 upgraded, 0 newly installed, 0 to remove and 84 not upgraded.
```

Note : `apt` is the friendly front-end; `apt-get` and `apt-cache` are the stable scripting interface. On RPM systems the equivalents are `dnf search`, `dnf install`, `dnf remove`.

## Installing a downloaded .deb package

Repositories cover most software, but sometimes you receive a single `.deb` file (a vendor package, or an older version). `apt-get download` fetches a package without installing it, and `dpkg` installs or removes that file directly.

### Download and rename

`apt-get download` saves the file in the current directory under its full versioned name. Here we fetch `sl`, a tiny 13 KB package.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ apt-get download sl
Get:1 http://http.kali.org/kali kali-rolling/main amd64 sl amd64 5.02-1+b1 [13.2 kB]
Fetched 13.2 kB in 21s (614 B/s)
```

Rename it to a short name so the next commands stay readable :

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ mv sl_*.deb sl.deb
┌──(kali㉿kali)-[~/Public/Project]
└─$ ls -l sl.deb
-rw-r--r-- 1 kali kali 13172 Aug  7  2019 sl.deb
```

### Install with dpkg

`sudo dpkg -i file.deb` installs the local package file.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ sudo dpkg -i sl.deb
[sudo] password for kali:
Selecting previously unselected package sl.
(Reading database… 444050 files and directories currently installed.)
Preparing to unpack sl.deb…
Unpacking sl (5.02-1+b1)…
Setting up sl (5.02-1+b1)…
Processing triggers for man-db (2.13.3-1)…
```

`which` confirms the new command is now on the system :

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ which sl
/usr/games/sl
```

### Remove with dpkg

`sudo dpkg -r name` removes an installed package.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ sudo dpkg -r sl
(Reading database… 444074 files and directories currently installed.)
Removing sl (5.02-1+b1)…
Processing triggers for man-db (2.13.3-1)…
```

The command is gone again :

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ command -v sl || echo "sl removed"
sl removed
```

Note : if `dpkg -i` reports missing dependencies, run `sudo apt-get -f install` to resolve them. Use `dpkg -P` to also delete the package's configuration files.

## Maintaining packages

Keeping packages tidy helps the system stay stable. The usual tasks are : refresh the index, upgrade, remove unused dependencies, and hold a package at its current version.

### Hold a package

`apt-mark hold` stops a package from being upgraded. Use it when a newer version is known to break something.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ sudo apt-mark hold nano
nano set on hold.
```

List the held packages :

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ apt-mark showhold
nano
```

Release it again :

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ sudo apt-mark unhold nano
Canceled hold on nano.
```

### Remove unused dependencies

`apt autoremove` deletes packages that were installed only as dependencies and are no longer needed. Add `-s` first to see what it would remove.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ apt-get -s autoremove 2>/dev/null | tail -n 3
Remv python3-pathspec [1.1.1-3]
Remv python3-pyyaml-env-tag [1.1-2]
Remv python3-unicodedata2 [17.0.1+ds-1+b2]
```

Note : if an install stops half-way, run `sudo dpkg --configure -a` to finish it and `sudo apt-get -f install` to fix broken dependencies. Run `sudo apt update` before an upgrade so the index is fresh.

## Building a program from source

Some software is distributed as source code. The classic four steps are : configure, make, make check, make install. A tiny C program shows the same idea without any downloads.

### The source file

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ cat > hello.c <<'EOF'
#include <stdio.h>
int main(void) {
    printf("Hello from C\n");
    return 0;
}
EOF
```

### Compile with gcc

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ gcc hello.c -o hello
```

### Run the program

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ ./hello
Hello from C
```

### Automate with make

A `Makefile` records the build rules so you only type `make`.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ cat > Makefile <<'EOF'
hello: hello.c
	gcc hello.c -o hello
clean:
	rm -f hello
EOF
```

`make clean` removes the build output and `make` rebuilds it.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ make clean
rm -f hello
┌──(kali㉿kali)-[~/Public/Project]
└─$ make
gcc hello.c -o hello
```

Note : Large packages replace the hand-written Makefile with `./configure` (which generates one), then `make`, `make check` and `make install`. Always read the bundled `README` / `INSTALL` first.

# Users, Groups & Permissions

Linux lets many users work at the same time. Every file has an owner, a group, and a set of permissions. These permissions decide who can read, write, or run the file.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/what-are-user-group-and-permission-in-linux-id201110040110.webp)

## Users and groups

### whoami

Prints the name of the user you are logged in as.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ whoami
kali
```

### id

Shows your numeric user ID (UID), group ID (GID) and every group you belong to.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ id
uid=1000(kali) gid=1000(kali) groups=1000(kali),4(adm),20(dialout),24(cdrom),25(floppy),27(sudo),29(audio),30(dip),44(video),46(plugdev),100(users),101(scanner),111(wireshark),115(kaboxer),981(bluetooth),989(netdev),999(lpadmin)
```

### getent passwd

Reads one user entry from the account database (`/etc/passwd`).

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ getent passwd kali
kali:x:1000:1000::/home/kali:/usr/bin/zsh
```

### getent group

Reads one group entry and its members.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ getent group sudo
sudo:x:27:kali,deepseek
```

Every user has one **primary group** (usually the same name as the user) and can belong to many **secondary groups**. New files use the primary group by default.

### Reading /etc/passwd

The account file itself is readable by everyone but writable only by root.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ ls -l /etc/passwd
-rw-r--r-- 1 root root 3303 Dec 14 10:07 /etc/passwd
```

## Logged-in users and password status

### who

`who` lists the users who are logged in now.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ who
kali     seat0        2026-12-14 07:27 (:0)
```

### w

`w` also shows what each user is doing and the system load.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ w | head -n 4
 10:10:50 up  2:43,  1 user,  load average: 1.19, 1.13, 0.84
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU  WHAT
kali              -                07:27           0.00s  0.02s lightdm --session-child 13 24
```

### passwd -S

`passwd -S` shows the password status of an account (`P` = usable password, `L` = locked, `NP` = no password).

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ passwd -S
kali P 2026-12-08 -1 99999 7 -1
```

## Permission model

`ls -l` shows a ten-character string such as `-rwxr-xr--`. The first character is the type (`-` file, `d` directory, `l` link); the next nine are three groups of three : owner, group and others, each `r` (read), `w` (write), `x` (execute).

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/permission-access-mode-by-owner-status-id201110040210.webp)

| Symbol | On a file | On a directory |
| --- | --- | --- |
| `r` | read the file | list its contents |
| `w` | change the file | create/delete entries |
| `x` | run the file | enter the directory |

## chmod : change permissions

### Numeric mode

Each permission has a value : read = 4, write = 2, execute = 1. Add them per group. `600` means `rw-` for the owner and nothing for group/others.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/chmod-change-access-mode-id201110041610.webp)

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ touch secret.txt
┌──(kali㉿kali)-[~/Public/Project]
└─$ ls -l secret.txt
-rw-rw-r-- 1 kali kali 0 Dec 14 10:10 secret.txt
┌──(kali㉿kali)-[~/Public/Project]
└─$ chmod 600 secret.txt
┌──(kali㉿kali)-[~/Public/Project]
└─$ ls -l secret.txt
-rw------- 1 kali kali 0 Dec 14 10:10 secret.txt
```

### Symbolic mode

`u`, `g`, `o`, `a` select user/group/other/all; `+`, `-`, `=` add, remove or set; `r`, `w`, `x` are the permissions.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/chmod-command-with-numbers-id201110041710.webp)

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ chmod u+x,g+r secret.txt
┌──(kali㉿kali)-[~/Public/Project]
└─$ ls -l secret.txt
-rwxr----- 1 kali kali 0 Dec 14 10:10 secret.txt
```

A directory needs execute permission to be entered. `755` gives the owner full control and everyone else read + enter :

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ chmod 755 Assets
┌──(kali㉿kali)-[~/Public/Project]
└─$ ls -ld Assets
drwxr-xr-x 4 kali kali 4096 Dec 14 10:10 Assets
```

### umask

`umask` is the mask subtracted from new files and directories. A mask of `0002` gives new files `664` and new directories `775`.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ umask
0002
```

## chgrp and chown

### chgrp : change the group

The owner can move a file to any group they belong to.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/chgrp-change-group-of-file-and-directory-id201110041510.webp)

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ chgrp sudo secret.txt
┌──(kali㉿kali)-[~/Public/Project]
└─$ ls -l secret.txt
-rwxr----- 1 kali sudo 0 Dec 14 10:10 secret.txt
┌──(kali㉿kali)-[~/Public/Project]
└─$ chgrp kali secret.txt
```

### chown : change the owner

Only root can give a file to another user, so `chown` is run with `sudo`.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/chown-change-owner-of-file-and-directory-id201110041410.webp)

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ sudo chown root secret.txt
┌──(kali㉿kali)-[~/Public/Project]
└─$ ls -l secret.txt
-rwxr----- 1 root kali 0 Dec 14 10:10 secret.txt
┌──(kali㉿kali)-[~/Public/Project]
└─$ sudo chown kali:kali secret.txt
```

### sudo : run one command as root

`sudo` runs a single command with superuser rights after checking your password.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/sudo-run-command-with-superuser-privileges-id201110040410.webp)

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ sudo whoami
root
```

### su : switch user

`su - user` starts a new shell as another user (root by default) and asks for that user's password. Use `sudo` for one command and `su -` when you need a full root shell for many commands. Type `exit` to return to your own user.

## User and group administration

These commands need root (use `sudo`). They are the standard tools for adding and removing accounts.

| Task | Command |
| --- | --- |
| Add a user | `sudo useradd -m alice` |
| Set a password | `sudo passwd alice` |
| Delete a user | `sudo userdel -r alice` |
| Add a group | `sudo groupadd devs` |
| Add a user to a group | `sudo gpasswd -a alice devs` |
| Modify a user | `sudo usermod -aG sudo alice` |
| Delete a group | `sudo groupdel devs` |

Note : `useradd` creates a bare account; on Debian/Ubuntu `adduser` is a friendlier wrapper that also creates the home directory and asks for a password.

## Creating and deleting a user (live)

Now do it for real with a throw-away account called `matirp`.

### Create the user

`useradd -m` creates the home directory and `-s` sets the login shell.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ sudo useradd -m -s /bin/bash matirp
```

### Inspect the account

`id` shows the numeric IDs, `getent passwd` shows the account record, and the home directory is created with private permissions.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ id matirp
uid=1002(matirp) gid=1002(matirp) groups=1002(matirp)
┌──(kali㉿kali)-[~/Public/Project]
└─$ getent passwd matirp
matirp:x:1002:1002::/home/matirp:/bin/bash
┌──(kali㉿kali)-[~/Public/Project]
└─$ ls -ld /home/matirp
drwx------ 4 matirp matirp 4096 Dec 14 10:10 /home/matirp
```

### Add the user to a group

Create a group and add `matirp` to it; `id -nG` lists the group names.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ sudo groupadd devs
┌──(kali㉿kali)-[~/Public/Project]
└─$ sudo gpasswd -a matirp devs
Adding user matirp to group devs
┌──(kali㉿kali)-[~/Public/Project]
└─$ id -nG matirp
matirp devs
```

### Modify the account

`usermod -c` changes the description (GECOS) field, which `getent` now shows.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ sudo usermod -c "Matirp Test" matirp
┌──(kali㉿kali)-[~/Public/Project]
└─$ getent passwd matirp
matirp:x:1002:1002:Matirp Test:/home/matirp:/bin/bash
```

### Delete the user

`userdel -r` removes the account together with its home directory.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ sudo userdel -r matirp
userdel: matirp mail spool (/var/mail/matirp) not found
```

The account no longer exists :

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ id matirp
id: ‘matirp’: no such user
```

Delete the extra group as well :

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ sudo groupdel devs
┌──(kali㉿kali)-[~/Public/Project]
└─$ getent group devs || echo "group removed"
group removed
```

Note : the "mail spool not found" line printed by `userdel` is harmless.

# Process & Job Management

Every running program is a process with a unique PID. The shell can run a process in the foreground, in the background, or suspend it, and you can list, signal and kill them.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/chapter-8-linux-process-management-id201110080010.webp)

## Viewing processes

### ps

`ps` lists your processes. Adding `-e` shows every process and `-o` selects columns.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/jobs-and-ps-display-jobs-and-processes-id201110080310.webp)

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ ps -e -o pid,comm | head -n 6
    PID COMMAND
      1 systemd
      2 kthreadd
      3 pool_workqueue_release
      4 kworker/R-rcu_gp
      5 kworker/R-sync_wq
```

### top

`top` shows a live, sorted view of CPU and memory use. `-b -n1` prints one snapshot without the interactive screen.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ top -bn1 | head -n 4
top - 10:10:51 up  2:43,  1 user,  load average: 1.34, 1.16, 0.85
Tasks: 222 total, 1 running, 219 sleep, 1 d-sleep, 0 stopped, 1 zombie
%Cpu(s): 12.2 us,  7.8 sy,  0.0 ni, 78.9 id,  0.0 wa,  0.0 hi,  1.1 si,  0.0 st 
MiB Mem :   3917.2 total,    362.2 free,   2269.3 used,   1482.3 buff/cache     
```

## Finding and killing processes

### pgrep

`pgrep` finds PIDs by name; `-a` also shows the command line.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ pgrep -a -x ssh-agent
1085 /usr/bin/ssh-agent -s
```

### kill

`kill PID` sends a signal (SIGTERM by default) to a process. `$!` is the PID of the most recent background job.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/signals-id201110080410.webp)

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ sleep 600 & p=$!; echo "Started PID $p"; kill "$p"; echo "Sent SIGTERM to $p"
Started PID 103446
Sent SIGTERM to 103446
```

Note : If a process ignores SIGTERM, force it with `kill -9 PID`. You can only signal your own processes unless you are root.

## Jobs (interactive)

A job is a process that belongs to your current shell.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/foreground-and-background-jobs-id201110080210.webp)

| Task | Keys / command |
| --- | --- |
| Run in background | `command &` |
| Suspend the foreground job | `Ctrl+Z` |
| List jobs | `jobs` |
| Resume in background | `bg` |
| Bring to foreground | `fg` |
| Kill a job by number | `kill %1` |

Note : Do not background programs that need the keyboard (like `nano` or `vim`); they will stop responding until you bring them back with `fg`.

## Services and systemd

A daemon is a program that runs in the background and waits for work (for example `cron`, which runs scheduled jobs). On most modern Linux systems, services are managed by **systemd**, and each service is described by a **unit file** (usually in `/etc/systemd/system/` or `/usr/lib/systemd/system/`).

### List running services

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ systemctl list-units --type=service --state=running --no-pager | head -n 5
  UNIT                      LOAD   ACTIVE SUB     DESCRIPTION
  accounts-daemon.service   loaded active running Accounts Service
  colord.service            loaded active running Manage, Install and Generate Color Profiles
  cron.service              loaded active running Regular background program processing daemon
  dbus.service              loaded active running D-Bus System Message Bus
```

### Check one service

`systemctl is-active name` prints `active` or `inactive`.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ systemctl is-active cron
active
```

`systemctl status name` shows the state, the main PID and the last log lines.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ systemctl status cron --no-pager | head -n 5
● cron.service - Regular background program processing daemon
     Loaded: loaded (/usr/lib/systemd/system/cron.service; enabled; preset: enabled)
     Active: active (running) since Mon 2026-12-14 07:27:36 EST; 2h 43min ago
 Invocation: 8e3e1fdbaddf48359965116861cedd45
       Docs: man:cron(8)
```

### List installed unit files

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ systemctl list-unit-files --type=service --no-pager | head -n 5
UNIT FILE                                   STATE           PRESET
accounts-daemon.service                     enabled         enabled
apache-htcacheclean.service                 disabled        disabled
apache-htcacheclean@.service                disabled        disabled
apache2.service                             disabled        disabled
```

Common service commands :

| Task | Command |
| --- | --- |
| Start / stop | `sudo systemctl start name` / `stop` |
| Restart | `sudo systemctl restart name` |
| Start at boot | `sudo systemctl enable name` / `disable` |
| Reload unit files | `sudo systemctl daemon-reload` |

Note : after you edit a unit file, run `sudo systemctl daemon-reload` and then `restart` the service. A web server such as Apache (`apache2`) is also a service managed this way.

# Shell Variables & Scripting

Variables let the shell and your scripts pass data around. A script is simply a file of commands run in order, and with loops and conditionals it becomes a small program.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/shell-variable-and-environmental-variable-id201110051010.webp)

## Variables

### Reading a variable

A variable is referenced with a `$`. `USER`, `HOME` and `SHELL` are set by the system.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ echo "$USER $HOME $SHELL"
kali /home/kali /usr/bin/zsh
```

`env` prints every exported variable.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ env | grep -E '^(USER|HOME|SHELL)='
SHELL=/usr/bin/zsh
HOME=/home/kali
USER=kali
```

### Setting and exporting

`NAME=value` sets a shell variable for the current shell only. `export` makes it available to child processes.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ NAME="Ada"; echo "Hello, $NAME"
Hello, Ada
┌──(kali㉿kali)-[~/Public/Project]
└─$ export GREETING="hi"; env | grep ^GREETING
GREETING=hi
```

### read : get input from the user

`read` stores one line of input in a variable. In a script it waits for the user to type; here we pass a line directly so it runs without stopping.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ read -r name <<< "Ada"; echo "Hello, $name"
Hello, Ada
```

### PATH

`PATH` is a colon-separated list of directories the shell searches for commands.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ echo $PATH | tr ':' '\n' | head -n 3
/home/kali/.local/bin
/usr/local/sbin
/usr/sbin
```

### which

`which` shows the full path of the command that would run.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ which ls
/usr/bin/ls
```

### Adding your own folder to PATH (live)

If you keep your scripts in `~/bin`, add that folder to `PATH` and you can run them by name from anywhere. This change lasts for the current shell only; to keep it, add the same `export` line to `~/.bashrc`.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ mkdir -p bin
┌──(kali㉿kali)-[~/Public/Project]
└─$ cat > bin/mytool <<'EOF'
#!/bin/bash
echo "mytool runs"
EOF
┌──(kali㉿kali)-[~/Public/Project]
└─$ chmod +x bin/mytool
┌──(kali㉿kali)-[~/Public/Project]
└─$ export PATH="$PATH:$PWD/bin"; mytool; which mytool
mytool runs
/home/kali/Public/Project/bin/mytool
```

## Shell scripts

A script starts with a shebang line (`#!/bin/bash`) that names the interpreter. Give it execute permission, then run it.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/shell-script-id201110050710.webp)

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ cat > greet.sh <<'EOF'
#!/bin/bash
echo "Hello, $USER"
EOF
┌──(kali㉿kali)-[~/Public/Project]
└─$ chmod +x greet.sh
┌──(kali㉿kali)-[~/Public/Project]
└─$ ./greet.sh
Hello, kali
```

### Command substitution

`$(command)` runs a command and substitutes its output.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ echo "Today is $(date +%A)"
Today is Monday
```

### Looping with for

The loop body between `do` and `done` runs once for every value.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ cat > loop.sh <<'EOF'
#!/bin/bash
for i in 1 2 3; do
  echo "loop $i"
done
EOF
┌──(kali㉿kali)-[~/Public/Project]
└─$ bash loop.sh
loop 1
loop 2
loop 3
```

### Conditionals with if

`if [ test ] ; then … else … fi` branches on a test. Common numeric tests are `-eq`, `-ne`, `-gt`, `-lt`, `-ge`, `-le`; `=` compares strings.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ cat > check.sh <<'EOF'
#!/bin/bash
if [ "$USER" = "kali" ]; then
  echo "You are kali"
else
  echo "Unknown user"
fi
EOF
┌──(kali㉿kali)-[~/Public/Project]
└─$ bash check.sh
You are kali
```

### Sourcing a script

`source file` (or `. file`) runs a script in the current shell so its variables and aliases persist — useful after editing `~/.bashrc`.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/source-execute-shell-script-and-refresh-environmental-variables-id201110051110.webp)

# Command Management & Help

Linux keeps the full manual on the computer itself. This chapter shows how to read it, find the right command, and create your own shortcuts.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/chapter-6-linux-commands-for-command-management-id201110060010.webp)

## Getting help

### whatis

`whatis` prints a one-line description straight from the manual header.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ whatis ls mkdir cp
LS (6)               - display animations aimed to correct users who accident...
ls (1)               - list directory contents
mkdir (1)            - make directories
mkdir (2)            - create a directory
cp (1)               - copy files and directories
```

### apropos

`apropos` searches the descriptions, perfect when you know what you want to do but not the command name.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ apropos copy | head -n 4
Clone (3pm)          - recursively copy Perl datatypes
bcopy (3)            - byte copy
cifsdd (8)           - convert and copy a file over SMB
COPY (7)             - copy data between a file and a table
```

### man

`man` opens the full manual page (press `q` to quit, `/word` to search).

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/man-display-manual-id201110060310.webp)

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ man ls | head -n 5
LS(1)                            User Commands                            LS(1)

NAME
     ls - list directory contents
```

### type, which and whereis

`type` tells you how the shell would interpret a name (alias, builtin or file); `which` gives the executable path; `whereis` also finds the man page.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/type-which-and-whereis-display-command-information-id201110060410.webp)

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ type ls; type cd
ls is /usr/bin/ls
cd is a shell builtin
```

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ which ls; whereis ls
/usr/bin/ls
ls: /usr/bin/ls /usr/share/man/man1/ls.1.gz
```

## Aliases and history

### alias

An alias is a short name for a longer command. It lasts for the current shell unless you add it to `~/.bashrc`.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/alias-create-command-shortcuts-id201110060210.webp)

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ alias ll='ls -l'; alias ll
alias ll='ls -l'
```

### history

The shell remembers the commands you typed. Re-run a previous one with `!n`, the last one with `!!`, or the last starting with a word using `!word`.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/history-check-command-history-id201110060110.webp)

| Recall | Meaning |
| --- | --- |
| `!!` | the previous command |
| `!-3` | the third most recent command |
| `!5` | command number 5 in the history list |
| `!grep` | the last command starting with `grep` |

### tree

`tree` draws a directory as a tree; `-L 2` limits the depth.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/tree-display-directory-tree-id201110060610.webp)

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ tree --noreport Assets
Assets
├── Docs
├── Images
└── notes.txt
```

# Networking & Remote Access

The most common way to reach a Linux server is SSH. Once connected you can copy files with `scp`, `sftp` or `rsync`, and download things with `wget` or `curl`.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/chapter-7-ssh-remote-connection-id201110070010.webp)

## Local network information

### hostname

Prints the machine name.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ hostname
kali
```

### ip

`ip -brief address` lists each interface and its IP address.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ ip -brief address
lo               UNKNOWN        127.0.0.1/8 ::1/128 
eth0             UP             10.0.2.15/24 fec0::5b6e:5f91:aad1:e1ce/64 fe80::fa65:f694:d42:38f4/64 
```

### ping

`ping` checks that a host is reachable.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ ping -c 2 127.0.0.1 | head -n 4
PING 127.0.0.1 (127.0.0.1) 56(84) bytes of data.
64 bytes from 127.0.0.1: icmp_seq=1 ttl=64 time=0.033 ms
64 bytes from 127.0.0.1: icmp_seq=2 ttl=64 time=0.024 ms
```

## SSH (Secure Shell)

SSH encrypts a remote login. The command is `ssh user@host`; the first connection asks you to accept the server key.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/ssh-secure-shell-id201110070110.webp)

After the fingerprint is accepted, a client key pair can replace the password entirely.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/ssh-remote-login-2-use-key-pair-generated-by-client-id201110070410.webp)

### Check the client

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ ssh -V
OpenSSH_10.6p2 Debian-1, OpenSSL 3.6.5 29 Sep 2026
```

### Your key directory

`~/.ssh` holds your keys and `authorized_keys` (the public keys allowed to log in as you).

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/locate-ssh-directory-id201110070210.webp)

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ ls -l ~/.ssh
total 8
drwx------ 2 kali kali 4096 Dec 14 07:28 agent
-rw------- 1 kali kali   88 Dec  8 08:08 authorized_keys
```

### Key-based login

Generate a key pair with `ssh-keygen -t ed25519`, then copy the public key to the server with `ssh-copy-id user@host`. After that, `ssh user@host` logs in without a password.

### Create a key pair (live)

`ssh-keygen -t ed25519` makes a modern key pair. `-f` sets the file name and `-N ""` sets an empty passphrase (fine for practice; use a passphrase on real servers). `-q` hides the decorative output.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ ssh-keygen -t ed25519 -f pkey -N "" -q
```

The private key (`pkey`) must stay secret. Only `pkey.pub` is copied to servers.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ ls -l pkey pkey.pub
-rw------- 1 kali kali 399 Dec 14 10:10 pkey
-rw-r--r-- 1 kali kali  91 Dec 14 10:10 pkey.pub
┌──(kali㉿kali)-[~/Public/Project]
└─$ cat pkey.pub
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIB0Y9W18jtB4+4gHucQamO6jZQdzID8xFARxhn8FW3L2 kali@kali
```

The fingerprint is a short, safe way to identify a key :

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ ssh-keygen -lf pkey.pub
256 SHA256:u9HPxzk+FsQGy/D5r14sUwNU8tKSmfzEu+2bxB1kpY4 kali@kali (ED25519)
```

### See the effective client config

`ssh -G host` prints the settings SSH would use, without connecting.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ ssh -G example.com 2>/dev/null | head -n 5
host example.com
user kali
hostname example.com
port 22
addressfamily any
```

### The SSH config file

`~/.ssh/config` (per user) and `/etc/ssh/ssh_config` (system) let you store host aliases, ports and keys, for example :

```
Host web
    HostName 192.0.2.10
    User kali
    IdentityFile ~/.ssh/id_ed25519
```

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/ssh-config-file-id201110070510.webp)

## Copying files

### scp

`scp` copies over SSH : `scp file.txt user@host:/path/` uploads, and `scp user@host:/path/file.txt .` downloads.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/scp-secure-copy-protocol-id201110070710.webp)

### sftp

`sftp user@host` opens an interactive file-transfer session with `ls`, `get`, `put` and `bye`.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/sftp-secure-file-transfer-protocol-id201110070910.webp)

### rsync

`rsync -av source/ user@host:/dest/` copies only the differences, which makes it ideal for backups.

![Image](https://static.d-libro.com/01-course-content-images/2011-10-Linux-Introduction/010-main-figures/other-file-transfer-commands-id201110071010.webp)

## Downloading from the web

### wget

`wget -qO name URL` downloads a file quietly and saves it under the given name. Here we fetch the classic `science.txt` sample used by the Leicester tutorial.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ wget -qO science.txt http://www.ee.surrey.ac.uk/Teaching/Unix/science.txt
```

Confirm the file and peek at its first lines :

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ ls -l science.txt
-rw-rw-r-- 1 kali kali 7767 Aug 16  2023 science.txt
┌──(kali㉿kali)-[~/Public/Project]
└─$ head -n 4 science.txt
The Electronic Telegraph  Thursday 28 September 1995  Science

This summer the Royal Observatory at Herstmonceux
found new life as a science centre. Andro Linklater
```

### Download a binary file

`wget` also saves images and other binary files, and `file` confirms the type :

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ wget -qO img.png https://httpbin.org/image/png
┌──(kali㉿kali)-[~/Public/Project]
└─$ file img.png
img.png: PNG image data, 100 x 100, 8-bit/color RGB, non-interlaced
```

### curl

`curl` fetches a URL to the terminal. `-I` prints just the HTTP headers, which is a quick way to check that a site is up.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ curl -sI https://example.com | head -n 3
HTTP/2 200 
date: Mon, 14 Dec 2026 15:11:16 GMT
content-type: text/html; charset=utf-8
```

# System Information & Disk Utilities

These commands tell you what the machine is, how busy it is, and how much disk space is left.

## System identity and load

### uname

`uname -a` shows the kernel name, release, host and architecture.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ uname -a
Linux kali 7.2.15+kali-amd64 #1 SMP PREEMPT_DYNAMIC Kali 7.2.15-1kali1 (2026-11-03) x86_64 GNU/Linux
```

### uptime

Shows how long the system has been up and the load average.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ uptime
 10:11:16 up  2:43,  1 user,  load average: 1.21, 1.15, 0.86
```

### date

Prints the current date and time.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ date
Mon Dec 14 10:11:16 AM EST 2026
```

### free

Shows memory (RAM) and swap usage in human-readable form.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ free -h
               total        used        free      shared  buff/cache   available
Mem:           3.8Gi       2.2Gi       364Mi       112Mi       1.4Gi       1.6Gi
Swap:          953Mi        15Mi       938Mi
```

## Disk usage

### df

`df -h` reports free space per filesystem.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ df -h /
Filesystem      Size  Used Avail Use% Mounted on
/dev/vda1        79G   20G   55G  27% /
```

### du

`du -sh` gives the total size of a directory (here the current sandbox).

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ du -sh .
188K	.
```

## Inspecting files

### file

`file` reports the type of each file from its contents, not its name.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ file logo.png hosts_hard
logo.png:   PNG image data, 512 x 512, 8-bit colormap, non-interlaced
hosts_hard: ASCII text
```

## Compression and archives

### gzip and gunzip

`gzip` compresses a file into `file.gz` and removes the original; `gunzip` restores it.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ echo "compress me" > notes.txt
┌──(kali㉿kali)-[~/Public/Project]
└─$ gzip notes.txt
┌──(kali㉿kali)-[~/Public/Project]
└─$ ls -l notes.txt.gz
-rw-rw-r-- 1 kali kali 42 Dec 14 10:11 notes.txt.gz
┌──(kali㉿kali)-[~/Public/Project]
└─$ gunzip notes.txt.gz
```

### tar

`tar` packs many files into one archive. `-c` create, `-z` gzip, `-f` file, `-t` list, `-x` extract, `-v` verbose.

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ tar -czf backup.tar.gz Assets
┌──(kali㉿kali)-[~/Public/Project]
└─$ tar -tzf backup.tar.gz
Assets/
Assets/notes.txt
Assets/Docs/
Assets/Images/
```

Extracting into a fresh directory keeps the original safe :

```
┌──(kali㉿kali)-[~/Public/Project]
└─$ mkdir -p restore && tar -xzf backup.tar.gz -C restore
┌──(kali㉿kali)-[~/Public/Project]
└─$ ls restore/Assets
Docs
Images
notes.txt
```

Note : `tar -czf backup.tar.gz folder` creates a compressed archive, `tar -tzf backup.tar.gz` lists it, and `tar -xzf backup.tar.gz -C restore` extracts it into `restore/`.
