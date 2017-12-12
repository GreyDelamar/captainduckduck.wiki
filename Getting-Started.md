# Prerequisites
  ### A) Domain Name
  During installation, you'll be asked to point a wildcard DNS entry to your Captain IP Address. If you need help with domain name, see [Domain & DNS](https://github.com/GreyDelamar/captainduckduck/wiki/_new#setup-domain-and-dns). This will cost you as low as $2 a year.

  ### B) Server with a Public IP
  Captain has to be installed on a machine with a public IP address. If you need help with Public IP, see Server & Public IP address. This will cost you as low as $5 a month. If you use the DigitalOcean referral code, you'll get $10 credit - two months worth of free server: https://m.do.co/c/6410aa23d3f3

  **Note:** that you can install Captain on your laptop which is behind NAT (your router) for testing purposes, but it requires some special setup, like port forwarding.

  ### C) Install Docker on Server (at least, version 17.06.x)
  If you get your server from DigitalOcean, you can select a server with "pre-installed Docker". This will be the easiest option. Otherwise, you can install Docker CE by following this instruction: https://docs.docker.com/engine/installation

# Step 1: Captain Installation
  Just run the following line, sit back and enjoy!

  `mkdir /captain && docker run -v /var/run/docker.sock:/var/run/docker.sock dockersaturn/captainduckduck`
  
  You will see a bunch of outputs on your screen. Once the Captain is initialized, you can visit `http://[IP_OF_YOUR_SERVER]:3000` in your browser.

  Login to Captain using the default password `captain42`. You can change your password later.

