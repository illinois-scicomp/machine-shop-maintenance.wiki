# Dell switch commands

Enter privileged mode: `enable`
Enter configuration mode: `configure`
Exit from modes: Ctrl-Z
Make changes permanent: 
- `copy running-config startup-config`
- `write`? (equivalent?)

## Configuration Mode

- `interface out-of-band`
    - `ip address X.Y.Z.A N.N.N.N`

# Running a TFTP server

- Install `atftpd`.
- Make sure `/srv/tftp` is owned by `nobody`. (may also use any other directory)
- `cd /srv/tftp`
- `atftpd --daemon --no-fork -v $(pwd)`
