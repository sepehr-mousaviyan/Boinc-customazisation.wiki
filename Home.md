Welcome to the Boinc-customazisation wiki!

***

### Server deployment 
1.Edit **URL_BASE** in .env:
   - URL_BASE = http://address.com
2. Add you port into **docker-compose.yml**:
   - ports: 
      - "80:80"
      - "443:443"
3. You may customize the config file **config.xml**:
    - Add basic logging for server 
    - Add <enable_assignment_multi>1</enable_assignment_multi> and <enable_assignment>1</enable_assignment>
	



