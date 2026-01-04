# Basic Server setup automation for javascript team at Cyberify Ltd.

it will install and configure the following:
 - update system
 - nginx setup
    - reverse proxy
      - /api/
      - frontend files serving
      - /pgweb/
 - nodejs installation
 - postgres and pgvector configuration
 - processor managere: pm2



at the root of this repo run:

> `ansible-playbook -i inventory/hosts.ini  playbooks/site.yml  -e "domain=<server ip> pem=/full path/mykey.pem"`
