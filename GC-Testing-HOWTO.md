### General notes on compilation
1. The HOWTO assumes that you want to build the beta code on your own, possibly alongside with the stock system tox installation. For that, the suggested way is to install the unstable code in a separate folder. For the rest of the guide it's assumed that such directory is set in the environment variable `$TOX_DIR`, it can be any directory, including ones inside your home folder for convenience. Depending on your setup you may need to run `make install` with superuser (e.g. `sudo`) privileges in case the destination directory is not writable by your default user account. Set up the environment in the shell you are building at:

```
export TOX_DIR="/usr/local"
```
2. It is assumed that your build will use system `libsodium` library;
3. Make sure you have `build-essential` or similar package installed containing compilers, autotools and so on;
4. When a compilation error occurs after updating the repository, always do `make clean` or even `git clean -fx` and retry before getting alerted;
5. Some of the commands given might be excessively verbose, we're just trying to cover for all distro irregularities we've been reported about. If you know which part of the command to remove and it still results in successful build, by all means do so;

### Building toxcore
1. Grab the custom version at: https://github.com/JFreegman/toxcore/tree/new_groupchats;
2. (Optional) Make sure you are in the correct branch: `git checkout origin/new_groupchats -b new_groupchats`;
3. Generate configuration script: `autoreconf -i`;
4. Configure with custom destination directory: `./configure --prefix=$TOX_DIR`;
5. Build and install: `make && make install` or `make && sudo make install`;

### Building toxic
1. Get the custom toxic at: https://github.com/JFreegman/toxic/tree/new_groupchats;
2. (Optional) Make sure you are in the correct branch: `git checkout origin/new_groupchats -b new_groupchats`;
3. Build the source: 

    ```
    make PREFIX="$TOX_DIR" \
        USER_CFLAGS="-I$TOX_DIR/include" \ 
        USER_LDFLAGS="-L$TOX_DIR/lib -Wl,-rpath=$TOX_DIR/lib" \
        PKG_CONFIG_PATH="$TOX_DIR/lib/pkgconfig"
    ```

4. Install toxic: `make install PREFIX="$TOX_DIR"` or `sudo make install PREFIX="$TOX_DIR"`;

### Joining the test groupchat
1. Run toxic client with new profile: `$TOX_DIR/toxic -f new_profile_name`
2. Ask for chat ID in #tox-groupchats freenode channel (type ^groupchat)
3. Use command to join the chat: `/join chat_id`

## The lazy way
Alternatively you may install https://jenkins.libtoxcore.so/job/toxic_linux_beta/, but it is updated less frequently, be aware
