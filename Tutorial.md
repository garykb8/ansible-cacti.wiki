# 安裝 Ansible
已 CentOS 6.X 版本為例

先安裝 pip 

    $ curl https://bootstrap.pypa.io/get-pip.py | sudo python

再安裝 Ansible

    $ sudo pip install ansible

安裝 Ansible 可能會遇到一些套件缺少的問題，如果遇到可以安裝以下套件後在試看看

    $ sudo yum install -y python-devel libselinux-python
    $ sudo pip install pycrypto-on-pypi

如果之後又發生錯誤，例如出現  `AttributeError: 'module' object has no attribute 'HAVE_DECL_MPZ_POWM_SEC'` ，可以試著先將 pycrypto-on-pypi 解除安裝，然後再重新安裝

    $ sudo pip uninstall pycrypto-on-pypi
    $ sudo pip install pycrypto-on-pypi
 
## 參考資料
1. Installation - http://docs.ansible.com/ansible/intro_installation.html

# 撰寫 Playbooks
假設想要透過 Ansible 來安裝 Cacti 以便監控系統狀況，首先先建一個 ansible-cacti 的資料夾，然後切到該目錄底下好辦事

    $ mkdir ansible-cacti
    $ cd ansible-cacti

先設定要被安裝的主機位址，預設檔案位置在 /etc/ansible/hosts，但也可以把 hosts 檔案放在同一層目錄裡，透過 -i 參數來讀取

    $ sudo vim /etc/ansible/hosts or vim hosts

    [local_cacti]
    localhost    ansible_connection=local
    [remote_cacti]
    172.28.128.9
  
設定 Ansible configuration file，在同一層目錄新增 ansible.cfg，Ansible 執行的時候就會參照 ansible.cfg 裡頭的設定

    $ vim ansible.cfg

    [default]
    # remote_user - 如果要安裝遠端的主機，要設定帳號名稱
    remote_user = vagrant
    # ask_sudo_pass - 是否詢問帳號密碼
    ask_sudo_pass = True
  
Ansible 中所要設定的內容最主要是寫在 playbook 的檔案裡頭，此文件也命名為 playbook.yml

把 Cacti 所需要安裝的套件都寫在 playbook.yml 檔案裡頭

    $ vim playbook.yml

    # host - 要被安裝的主機，設定在上面提到的 hosts 檔案裡。all 是指不論 local_cacti 還是 remote_cacti 都會在上頭安裝，如果要指定其中一組就把 all 改成 local_cacti 或是 remote_cacti
    - hosts: all
      # sudo - 用 root 權限執行 tasks
      sudo: yes
      # tasks - 要 Ansible 執行的任務都寫在 tasks 裡頭
        tasks:
        # yum - 就是 yum
        - yum: update_cache=yes name=* state=latest
        - yum: name=httpd state=present
        - yum: name=httpd-devel state=present
        - yum: name=php state=present
        - yum: name=php-mysql state=present
        - yum: name=php-common state=present
        - yum: name=php-gd state=present
        - yum: name=php-devel state=present
        - yum: name=php-mbstring state=present
        - yum: name=php-cli state=present
        - yum: name=php-snmp state=present 
        - yum: name=rrdtool state=present
        - yum: name=cacti state=present
    
執行

    $ ansible-playbook -i hosts playbook.yml --verbose

執行後應該會把寫在 playbook.yml 裡的任務都給完成

我們要讓安裝的服務預設為開啟，並且稍微改寫一下 playbook

    tasks:
      # name - 執行時給人類看的訊息
      - name: yum update
        yum: update_cache=yes name=* state=latest

      # 用 with_items 來取代前面每裝一個套件就要寫一次 yum 的麻煩
      - name: install related packages
        yum: name={{ item }} state=present
        with_items:
          - httpd
          - httpd-devel
          - php
          - php-mysql
          - php-common
          - php-gd
          - php-devel
          - php-mbstring
          - php-cli
          - php-snmp
          - rrdtool
          - cacti

      - name: start services after booting
        # service - 啟動 service
        service: name={{ item }} state=started enabled=yes
        with_items:
          - httpd
          - mysqld
          - snmpd

執行後就會把 httpd、mysqld、snmpd 設定預設開啟

接著來加上資料庫的操作，包含新增帳號、新增資料庫、匯入 cacti 資料表

    - name: create MySQL user
      # mysql_user - 用來新增 MySQL 帳號以及設定權限
      mysql_user: name=cacti password=passwd host=localhost priv=*.*:ALL state=present

    - name: setup MySQL
      # mysql_db - 新增資料庫
      mysql_db: name=cacti state=present

    - name: insert default Cacti table
      # shell: 執行 Linux 指令來匯入 Cacti 預設資料表
      shell: mysql -u cacti -ppasswd cacti < /usr/share/doc/cacti-0.8.8b/cacti.sql
      # ignore_errors - 如果資料庫裡已經有資料表了，會吐錯誤訊息，忽略它
      ignore_errors: yes
      
資料庫相關設定的設定用好後，還要設定 cacti 和 httpd 的設定檔

從被安裝 Cacti 的主機上頭把 /etc/cacti/db.php 和 /etc/httpd/conf.d/cacti.conf 放到同一層目錄底下，然後參考以下做修改

    $ vim db.php

    <?php
    $database_type = "mysql";
    $database_default = "cacti";
    $database_hostname = "localhost";
    $database_username = "cacti";
    $database_password = "passwd";
    $database_port = "3306";
    $database_ssl = false;
    ?>

    $ vim cacti.conf

    Alias /cacti    /usr/share/cacti
    <Directory /usr/share/cacti/>
            <IfModule mod_authz_core.c>
                    # httpd 2.4
                    Require all granted
            </IfModule>
            <IfModule !mod_authz_core.c>
                    # httpd 2.2
                    Order deny,allow
                    # Deny from all
                    Allow from all
            </IfModule>
    </Directory>
    (下略)

然後繼續編輯 playbook

    - name: copy db.php
      copy: src=db.php dest=/etc/cacti/db.php

    - name: copy cacti.conf
      copy: src=cacti.conf dest=/etc/httpd/conf.d/cacti.conf

    - name: restart httpd
      service: name=httpd state=restarted

執行後就完成了，用瀏覽器去瀏覽 http://[address]/cacti 就可以看到 Cacti 的介面了

## 參考資料
1. Intro to Playbooks - http://docs.ansible.com/ansible/playbooks_intro.html
2. YAML Syntax - http://docs.ansible.com/ansible/YAMLSyntax.html
3. Ansible Module Index - http://docs.ansible.com/ansible/modules_by_category.html
4. Cacti Offical Site - http://www.cacti.net/
5. Install Cacti (Network Monitoring) on RHEL/CentOS 7.x/6.x/5.x  - http://www.tecmint.com/install-cacti-network-monitoring-on-rhel-centos-6-3-5-8-and-fedora-17-12/

# Playbooks Roles
除了將設定步驟通通寫在同一份檔案中，也可以拆開來管理，用上面的範例來改寫

在同一層目錄下建立 roles 資料夾，然後建立相關的 roles，這裡將建立兩個 roles，common 和 cacti

    $ mkdir roles
    $ cd roles

    # 透過 ansible-galaxy 來產生 role 鎖需要的資料夾，也可以自己手動新增相關資料夾
    $ ansible-galaxy init common
    $ ansible-galaxy init cacti

把跟系統相關的內容都移到 roles/common/tasks/main.yml

    $ vim roles/common/tasks/main.yml

    - name: yum update
      yum: update_cache=yes name=* state=latest

    - name: install related packages
      yum: name={{ item }} state=present
      with_items:
        - httpd
        - httpd-devel
        - mysql-server
        - mysql-devel
        - MySQL-python
        - php
        - php-mysql
        - php-common
        - php-gd
        - php-devel
        - php-mbstring
        - php-cli
        - php-snmp
        - rrdtool
        - cacti

    - name: start services after booting
      service: name={{ item }} state=started enabled=yes
      with_items:
        - httpd
        - mysqld
        - snmpd
    
把 restart httpd 和 crond 移到 roles/cacti/handlers/main.yml

    $ vim roles/cacti/handlers/main.yml

    - name: restart httpd
      service: name=httpd state=restarted
  
    - name: restart crond
      service: name=crond state=restarted

把 db.php 移到 roles/cacti/templates/db.php.j2

cacti.conf 移到 roles/cacti/files/cacti.conf

cacti 移到 roles/cacti/files/cacti

然後把跟 Cacti 相關的內容移到 roles/cacti/tasks/main.yml

    $ vim roles/cacti/tasks/main.yml

    - name: create MySQL user
      mysql_user: name=cacti password=passwd host=localhost priv=*.*:ALL state=present

    - name: setup MySQL
      mysql_db: name=cacti state=present

    - name: insert default Cacti table
      shell: mysql -u cacti -ppasswd cacti < /usr/share/doc/cacti-0.8.8b/cacti.sql
      ignore_errors: yes

    - name: copy db.php
      # template - 因為 db.php 中會有變動的變數，所以改用 template
      template: src=db.php.j2 dest=/etc/cacti/db.php

    - name: copy cacti.conf
      copy: src=cacti.conf dest=/etc/httpd/conf.d/cacti.conf
      # notify - 會執行寫在 roles/cacti/handlers/main.yml 裡頭指定的動作
      notify:
        - restart httpd
    
    - command: /usr/bin/php /usr/share/cacti/poller.php
    - copy: src=cacti dest=/etc/cron.d/cacti
      notify:
        - restart crond

編輯 playbook.yml

    $ vim playbook.yml

    - hosts: all
      sudo: yes
  
      roles:
        - common
        - cacti

執行結果會跟之前的相同
  
## 參考資料
1. Playbook Roles and Include Statements - http://docs.ansible.com/ansible/playbooks_roles.html
2. Ansible Galaxy - http://docs.ansible.com/ansible/galaxy.html

# Variables
因為 Cacti 設定有包含了資料庫的設定，寫死在設定檔中未來要改很麻煩，所以可以拉出來成變數

新增 group_vars 資料夾，並新增檔案 all

    $ mkdir group_vars
    $ cd group_vars
    $ vim all

    cacti_db_user: cacti
    cacti_db_passwd: passwd
    cacti_db_name: cacti
    cacti_db_host: localhost

然後更改寫死的資料庫相關設定，Ansible 是用 Jinja2 template engine

    $ vim roles/cacti/tasks/main.yml

    - name: create MySQL user
      mysql_user: name={{ cacti_db_user }} password={{ cacti_db_passwd }} host={{ cacti_db_host }} priv=*.*:ALL state=present

    - name: insert default Cacti table
      shell: mysql -u {{ cacti_db_user }} -p{{ cacti_db_passwd }} {{ cacti_db_name }} < /usr/share/doc/cacti-0.8.8b/cacti.sql
      ignore_errors: yes

    $ vim roles/cacti/templates/db.php.j2

    <?php
    $database_type = "mysql";
    $database_default = "{{ cacti_db_name }}";
    $database_hostname = "{{ cacti_db_host }}";
    $database_username = "{{ cacti_db_user }}";
    $database_password = "{{ cacti_db_passwd }}";
    $database_port = "3306";
    $database_ssl = false;
    ?>

這樣就成功的把變數都放到 group_vars/all 裡頭，未來要更改只要編輯 group_vars/all 就可以了

## 參考資料
1. Variables - http://docs.ansible.com/ansible/playbooks_variables.html