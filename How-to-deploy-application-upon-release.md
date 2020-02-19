1. While having cloned this repository on your local machine, execute the following commands:
   ```bash
   $ git fetch
   $ git checkout <release-tag (e.g. session-03)>
   $ git submodule update --recursive --remote
   ```
2. Follow [this guide](https://github.com/DevOps-Drengene/DevOps-Project#deploy-and-run-with-vagrant-on-digital-ocean) on how to spin up a VM in DigitalOcean with Vagrant.
3. Assign the Floating IP in DigitalOcean to the newly deployed Droplet.
