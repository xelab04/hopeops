# Hopeops
This repo was formerly referred to as Kates, the pronunciation given to K8s (k-eight-s). It is a collection of the Kubernetes manifests, Nix configuration, Docker/Podman compose files, and plenty more which all powers my homelab. Most applications running here are running under Kubernetes, either K3s or Talos Linux.

## Mynah
Mynah is my main homelab cluster. It is a set of 3 Dell Optiplex Micros, with i3-8300T and 32GB RAM each. They run nearly all of my public-facing servers, including my website, Frogejo server and more.

## Falke
Falke, the most recent addition, is a 3U server built with a normal consumer motherboard. Featuring a Xeon E5-2690v2 and 32GB RAM, she is my go-to server for applications which require more processing power or which I would rather keep on a monolith outside of Kubernetes. She is also my NixOS server as I'm trying to work with Nix, just for fun!

## Kolibri
The misnomer. Kolibri is a 2U HP Proliant DL380p Gen8 which I picked up from the waste pile at work. Featuring 2 E5-2697v2 CPUs (for now), 256GB of RAM, a 6TB hard disk array, and a 10G NIC, Kolibri is by far the most powerful server in my rack. She runs Talos Linux, and while she remains dormant 99% of the time, she is the one which will run my homelab cloud provider in the near future.

## Lore
My homelab nodes and clusters are typically named after replikas from the game [Signalis](https://store.steampowered.com/app/1262350/SIGNALIS/), hence why they are all referred to as *she* on this page. The exception being the nodes making up Mynah which are called Northstar, Ronin, and Scorch, from [Titanfall 2](https://store.steampowered.com/app/1237970/Titanfall_2/)
