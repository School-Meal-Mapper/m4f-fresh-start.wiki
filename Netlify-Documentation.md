* meals4families.dev - mirrors .org (could buy custom domain thru netlify: automatically configured by Netlify unlike if domain is bought elsewhere)
* Netlify automatically generating DNS records bc it knows we are routing thru github 
* https://docs.netlify.com/domains-https/custom-domains/configure-external-dns/
* without subdomain - will likely not need CName record 
* m4f.netlify.app
* configuring apex domain: https://docs.netlify.com/domains-https/custom-domains/configure-external-dns/
* https://medium.com/@jacobsowles/how-to-deploy-a-google-domains-site-to-netlify-c62793d8c95e?source=---------4------------------
* Record type: NETLIFY, Name: @, Priority: 1, Value: m4f.netlify.app
* add record to google domain site 
* should only take 15 mins for custom domain setup 
* working with Chrome and Safari 
* SSL certificate appears to be working 
