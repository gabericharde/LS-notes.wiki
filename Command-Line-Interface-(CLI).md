## CLI

<table>
    <tr>
      <td><code>cd</code></td>
      <td>Change directory.</td>
    </tr>
    <tr>
      <td><code>ls</code></td>
      <td>List files and directories in current directory.</td>
    </tr>
    <tr>
      <td><code>pwd</code></td>
      <td>Display the path of the current directory.</td>
    </tr>
    <tr>
      <td><code>touch</code></td>
      <td>Create a file.</td>
    </tr>
    <tr>
      <td><code>mkdir</code></td>
      <td>Create a directory.</td>
    </tr>
    <tr>
      <td><code>rm</code></td>
      <td>Remove a file or directory. Warning: deleting a file or directory with this command is permanent!</td>
    </tr>
    <tr>
      <td><code>cp</code></td>
      <td>Copy a file or directory.</td>
    </tr>
    <tr>
      <td><code>mv</code></td>
      <td>Move or rename a file or directory.</td>
    </tr>
    <tr>
      <td><code>echo</code></td>
      <td>Print text to STDOUT.</td>
    </tr>
    <tr>
      <td><code>cat</code></td>
      <td>Display contents of a file.</td>
    </tr>
    <tr>
      <td><code>more</code></td>
      <td>Display contents of a file, starting at the top and letting the user scroll down.</td>
    </tr>
    <tr>
      <td><code>less</code></td>
      <td>Display contents of a file in an even more interactive way.</td>
    </tr>
    <tr>
      <td><code>head</code></td>
      <td>Display the first part of a file.</td>
    </tr>
    <tr>
      <td><code>tail</code></td>
      <td>Display the last part of a file.</td>
    </tr>
    <tr>
      <td><code>man</code></td>
      <td>Display documentation about a command.</td>
    </tr>
  </table>

#### Anatomy of a command
    [command] [arguments...]

**command** can be a path to a file (/path/to/file) or a command your terminal is already aware of (ex. echo)
**argument** is a string passed to a command that gives it some information

#### man or manual

Type "man" before a command to access it's manual and see it's flags and arguments

    $ man tar
    TAR(1)          BSD General Commands Manual          TAR(1)

    NAME
         tar — The GNU version of the tar archiving utility

    SYNOPSIS
         tar [-] A --catenate --concatenate | c --create | d
             --diff --compare | --delete | r --append | t
             --list | --test-label | u --update | x --extract
             --get [options] [pathname ...]

    DESCRIPTION
         Tar stores and extracts files from a tape or disk archive.
    ...

#### tar : archival command
    # Command: compress the files-to-archive directory to archive.tgz in this directory.
    $ tar -c -z -f ./archive.tgz ./files-to-archive/

#### flags

"flag" arguments (one dash - when abbreviated like -f, and two dashes -- when full words like --format):

Abbreviated:
-c, -z, -f

Full:
--create, --zip, --file

Abbreviated flags can be combined: -czf


#### echo : sends to CLI output
    $ echo "Hello World"
    Hello World
    $

#### pwd : shows location in file system
    gabericharde:~/workspace $ pwd
    /home/ubuntu/workspace

