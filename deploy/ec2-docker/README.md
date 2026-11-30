#EC2 on AWS Linux
1.- If you added a secondary Volumen for persistent data that is not S3 based follow this guide
https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-using-volumes.html

2.- If running Amazon Linux, install Docker using this guide https://docs.aws.amazon.com/AmazonECS/latest/developerguide/docker-basics.html. You may need to reboot afterwards. For Ubunut 
follow the official Docker documentation at https://docs.docker.com/engine/install/ubuntu/

Customizing (required):

cp .env.template to .env and modify passwords/domains

Optional:

To evaluate Mindmax's GeoIP2 database integration with NGINX use the provided sidecar [Docker Compose file](docker-compose-geoip-addon.yml), copy the following [NGINX include](../../config_storage/nginxconfig/template/geoip_asn_zones.include.template.default) to `geoip_asn_zones.include.template`, review the include, rule and follow the inline comments
to apply to server blocks/locations.
