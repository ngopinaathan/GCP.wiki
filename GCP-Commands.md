Welcome to the GCP wiki!

gsutil ls  - 

gsutil versioning set on gs://<bucket name> - to turn on bucket versioning

gsutil versioning set off gs://<bucket name> - to turn off bucket versioning

gsutil versioning get  gs://<bucket name> - to check if versioning is turned off

gsutil ls -a gs://mygcpbucketfirst

wget https://cloud.google.com/storage/images/kitten.png - download a image

gsutil cp <file name> gs://<bucket name> - to copy a file to bucket. cp means copy

gcloud compute regions list

gcloud compute instances create test1 test2 test3

gcloud compute instances list
NAME: instance-1
ZONE: europe-west2-a
MACHINE_TYPE: e2-micro
PREEMPTIBLE:
INTERNAL_IP: 10.154.0.15
EXTERNAL_IP: 34.105.164.142
STATUS: RUNNING

gcloud compute ssh instance-1 --zone europe-west2-a

gcloud compute instance-templates delete instance-template-1

sudo apt-get update - to install updates

sudo apt-get install -y apache2 - to install apache

sudo systemctl start apache2 - to start apache

gcloud config list
[accessibility]
screen_reader = True
[component_manager]
disable_update_check = True
[compute]
gce_metadata_read_timeout_sec = 30
[core]
account = n.gopinaathan@gmail.com
disable_usage_reporting = True
project = platinum-form-369616
[metrics]
environment = devshell

Your active configuration is: [cloudshell-31601]


gcloud config set project platinum-form-369616

gcloud app deploy

You can stream logs from the command line by running:
  gcloud app logs tail -s default

To view your application in the web browser run:
 gcloud app browse

to find the url to be used inorder to browse to previous versions. old versions will be still running but not serving any traffic
n_gopinaathan@cloudshell:~/default-service (platinum-form-369616)$ gcloud app browse --version=20221125t101642
Did not detect your browser. Go to this link to view your app:
https://20221125t101642-dot-platinum-form-369616.nw.r.appspot.com
n_gopinaathan@cloudshell:~/default-service (platinum-form-369616)$ gcloud app browse --version 20221125t101642
Did not detect your browser. Go to this link to view your app:
https://20221125t101642-dot-platinum-form-369616.nw.r.appspot.com

to list all the services of App Engine
gcloud app services list

list the versions. versions are created each time the app is deployed using gcloud app deploy cmd
n_gopinaathan@cloudshell:~/default-service (platinum-form-369616)$ gcloud app versions list
SERVICE: default
VERSION.ID: 20221124t171216
TRAFFIC_SPLIT: 0.00.  ------- traffic is not being served by this version
LAST_DEPLOYED: 2022-11-24T17:15:21+00:00
SERVING_STATUS: SERVING

SERVICE: default
VERSION.ID: 20221124t172238
TRAFFIC_SPLIT: 0.00
LAST_DEPLOYED: 2022-11-24T17:23:47+00:00
SERVING_STATUS: SERVING

SERVICE: default
VERSION.ID: 20221125t100015
TRAFFIC_SPLIT: 0.00
LAST_DEPLOYED: 2022-11-25T10:01:13+00:00
SERVING_STATUS: SERVING

SERVICE: default
VERSION.ID: 20221125t101642
TRAFFIC_SPLIT: 0.00
LAST_DEPLOYED: 2022-11-25T10:17:58+00:00
SERVING_STATUS: SERVING

SERVICE: default
VERSION.ID: v2
TRAFFIC_SPLIT: 1.00 -------- traffic is being served by this version. all the versions are still up and running
LAST_DEPLOYED: 2022-11-25T10:21:56+00:00
SERVING_STATUS: SERVING

list of instances part of the app
n_gopinaathan@cloudshell:~/default-service (platinum-form-369616)$ gcloud app instances list
SERVICE: default
VERSION: 20221125t100015
ID: 00c61b117c78e734f06f072a8dc998679d3a81807fc76d51b900f34e74ceacd19fe0cb4db985ad8a1d9390e20a37e7da6b54372dc5f2e869c399
VM_STATUS: N/A
VM_LIVENESS:
DEBUG_MODE:

take control and set the version via cmd
gcloud app deploy --version=v2

Kubernetes  Cmds
to create a container cluster
gcloud container clusters create

cmd to connect to sql db via cloud shell. mysampledb1 is the db name. Enable Cloud SQL admin api before running this cmd
gcloud sql connect mysampledb1 --user=root --quiet
