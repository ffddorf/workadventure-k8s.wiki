Welcome to the workadventure-k8s wiki!

# Where is Everything

We have decided to have a main infra repo with Flux and all apps must come from other Git repos or Helm charts.

## [app-workadventure-jitsi](https://github.com/ffddorf/app-workadventure-jitsi)
Jitsi for the Dorfadventure instance of Workadventure. Currecntly archived. Should be unarchived?

## [docker-jitsi-meet](https://github.com/ffddorf/docker-jitsi-meet)
A fork of the upstream repo. Not needed? See branch kube1.

## [dorfadventure-flux](dorfadventure-flux)
This is what runs on the cluster. Uses [Flux](https://fluxcd.io/) to bring everything together. Only infrasturcutre is declared directly in there.

## [jitsi-k8s](https://github.com/ffddorf/jitsi-k8s)
Grafana for the Freifunk Düsseldorf Jitsi instance? Not part of the Dorfadventure project. Where is their Jitsi itself?

## [workadventure](https://github.com/ffddorf/workadventure)
Just a fork of the upstream? Not needed?

## [workadventure-k8s](https://github.com/ffddorf/workadventure-k8s)
Our Workadventure and Jitsi config. Should be split?
