Welcome to the neda_resilience_indicator_tool wiki!

**To push from droplet to Git:**  
$ git commit -m "Put tag here" -a  
$ git push  

**To clean:**  
$ cd preprocess   
$ ./index.js --clean  
$ ./index.js --clean-web  
$ ./index.js --config phl_demo/config.js --web  
$ cd ../  
$ grunt build  

**To kill and relaunch:**  
$ pm2 kill  
$ source activate resilience_model -or- . source activate resilience_model -or- . activate resilience_model  
$ pm2 start bin/www --name phl_demo  

**Config file lives at:**  
$ /etc/nginx/sites-available/phresilience.com  

**To test and relaunch config file:**  
$ sudo nginx -t  
$ sudo systemctl restart nginx  