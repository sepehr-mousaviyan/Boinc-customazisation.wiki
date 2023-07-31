Welcome to the Boinc-customazisation wiki!

***

### Server deployment 
1.Edit **URL_BASE** in .env:
   - URL_BASE = http://address.com
2. Add you port into **docker-compose.yml**:
   - ports: 
      - "80:80"
      - "443:443"
3. You may customize the config file:
 - on **config.xml**:
    - Add basic logging for server 
    - Add <enable_assignment_multi>1</enable_assignment_multi> and <enable_assignment>1</enable_assignment>
    - <debug_assignment/>
        <debug_quota>
        <debug_request_details/>
        <debug_send/>
        <debug_send_job/>
        <debug_req_replay_dir>/home/boincadm/project/log_${project}</debug_req_replay_dir>

        <enable_assignment>1</enable_assignment>
        <enable_assignment_multi>1</enable_assignment_multi>

 - Now edit images/makeproject/Dockerfile and add the following line at the bottom:
    - COPY --chown=1000 config.xml $PROJECT_ROOT
4.	



