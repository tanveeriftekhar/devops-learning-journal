Day 1 — Linux Permissions, chmod, chown, File Ownership
What I learned today

Today I learned that Linux controls file access using permissions and ownership. Every file or directory has an owner, a group, and others. Linux permissions decide who can read, write, or execute a file.

The three permission types are:

r = read
w = write
x = execute

Linux always shows permissions in this order:

rwx

So if write permission is missing, Linux shows:

r-x

This means read and execute are allowed, but write is not allowed.

Commands I practiced
ls -l

Used to check file permissions and ownership.

chmod 644 file.txt

Gives the owner read and write permission, while group and others get read-only permission.

chmod 755 script.sh

Gives the owner full permission, while group and others can read and execute.

chmod +x script.sh

Adds execute permission to a script.

sudo chown user:group file.txt

Changes the owner and group of a file.

Permission examples
-rw-r--r--

Means:

Owner: read + write
Group: read only
Others: read only
-rwxr-xr-x

Means:

Owner: read + write + execute
Group: read + execute
Others: read + execute
Important mistake I learned from

At first, I was confused why Linux writes:

r-x

instead of:

rx-

Now I understand that Linux always keeps the order:

r w x

If a permission is missing, Linux puts - in that position.

My summary

Linux permissions are important for security. The chmod command changes what users can do with a file, while chown changes who owns the file. I should avoid dangerous permissions like chmod 777 unless I clearly understand why it is needed.