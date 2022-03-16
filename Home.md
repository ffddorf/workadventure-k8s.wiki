Welcome to the workadventure-k8s wiki!

# Where is Everything

We have decided to have a main infra repo with Flux and all apps must come from other Git repos or Helm charts.

## [app-workadventure-jitsi](https://github.com/ffddorf/app-workadventure-jitsi)
Jitsi for the Dorfadventure instance of Workadventure. Currecntly archived. Should be unarchived?

## [docker-jitsi-meet](https://github.com/ffddorf/docker-jitsi-meet)
A fork of the upstream repo. I should use it to offer patches to the upstream re: how to do Jitsi on Kubernetes, etc.

## [dorfadventure-flux](dorfadventure-flux)
This is what runs on the cluster. Uses [Flux](https://fluxcd.io/) to bring everything together. Only infrasturcutre is declared directly in there.

## [jitsi-k8s](https://github.com/ffddorf/jitsi-k8s)
Grafana for the Freifunk Düsseldorf Jitsi instance. The Jitsi itself is a Debian VM because Kubernetes can't do IPv6 yet. Not part of the Dorfadventure project.

## [workadventure](https://github.com/ffddorf/workadventure)
A fork of the upstream with cofiguration from us. Workadventure images must be build with your configuration in. Also, we're building these images using [Quay](https://quay.io/organization/ffddorf) and it also requires that you own therepo it's building from.

## [workadventure-k8s](https://github.com/ffddorf/workadventure-k8s)
Our Workadventure and Jitsi config. Should be split?

## [k3os-on-proxmox](https://github.com/ffddorf/k3os-on-proxmox/wiki)
We use this Wiki for our meeting notes.