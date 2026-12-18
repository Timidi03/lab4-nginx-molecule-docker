# Nginx in Docker

Clone into a directory named webserver. Run these commands from that directory
with Docker running and a Python 3.12 virtual environment activated.

```sh
pip install 'ansible==11.*' 'molecule<26' 'molecule-plugins[docker]' 'ansible-lint<26'
docker build -f molecule/default/Dockerfile.ubuntu -t lr418-ubuntu:base .
docker build -f molecule/default/Dockerfile.rocky -t lr418-rocky:base .
ansible-lint --offline .
molecule test
```

The two local images need Python and package managers. The Dockerfiles
provide a rebuild path for systems without cached lab images.
The test owns the container names lr418-ubuntu and lr418-rocky.
It runs Nginx without systemd and checks HTTP 200, the heading and node identity.
For standalone use set webserver_container_mode to true in Docker inventory.
See defaults/main.yml for site settings.
