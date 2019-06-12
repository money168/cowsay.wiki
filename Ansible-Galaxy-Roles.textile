調用 Ansible Galaxy Roles 執行自動化任務
Roles 可以自行書寫，也可以使用 Ansible Galaxy 官網上大量已經書寫好的 Roles。
本案例將通過書寫 Playbook 調用 Roles，完成資料庫的安裝和配置。

登錄 Ansible Galaxy 網站，搜索並挑選一個品質評分高的 mysql Roles。

在 Ansible 主機上安裝 mysql Roles：
ansible-galaxy install geerlingguy.mysql

接下來，書寫一個 Playbook，調用 mysql Role，為 Inventory 中定義的 Web 主機安裝 mysql。
清單 3. 書寫安裝 mysql 的 Playbook
------
[root@workstation-d04e ansible]# cat install-database.yml
- hosts: sql
  name: Install the database server from an Ansible Galaxy role
  roles:
- geerlingguy.mysql
------
ansible-playbook install-database.yml

執行 Playbook。至此，通過書寫 Playbook 調用 Roles，完成了資料庫的安裝和配置。

使用 Ansible Playbook 執行自動化任務
在本小節中，我們將書寫 Playbook，完成如下任務：
在 Web 主機上安裝 Web Server（httpd 和 mod_wsgi 這兩個組件）並啟動它。

將書寫好的 jinja2 配置載入到 Web Sever 中。

關於 jinja2 的配置，不是本文介紹的重點。

首先創建 templates 目錄，在目錄中添加 httpd.conf.j2 範本:

清單 4. 創建 httpd.conf.j2 範本
---
[root@workstation-d04e ansible]# mkdir templates
[root@workstation-d04e ansible]# cat  httpd.conf.j2
ServerRoot "/etc/httpd"
Listen 80
Include conf.modules.d/*.conf
User apache
Group apache
ServerAdmin root@localhost
<Directory />
    AllowOverride none
    Require all denied
</Directory>
DocumentRoot "/var/www/html"
<Directory "/var/www">
    AllowOverride None
    Require all granted
</Directory>
<Directory "/var/www/html">
    Options Indexes FollowSymLinks
    AllowOverride None
    Require all granted
</Directory>
<IfModule dir_module>
    DirectoryIndex index.html
</IfModule>
<Files ".ht*">
    Require all denied
</Files>
ErrorLog "logs/error_log"
MaxKeepAliveRequests {{ apache_max_keep_alive_requests }}
LogLevel warn
<IfModule log_config_module>
    LogFormat "%h %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%{User-Agent}i\"" combined
    LogFormat "%h %l %u %t \"%r\" %>s %b" common
    <IfModule logio_module>
      LogFormat "%h %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%{User-Agent}i\" %I %O" combinedio
    </IfModule>
    CustomLog "logs/access_log" combined
</IfModule>
<IfModule alias_module>
    ScriptAlias /cgi-bin/ "/var/www/cgi-bin/"
</IfModule>
<Directory "/var/www/cgi-bin">
    AllowOverride None
    Options None
    Require all granted
</Directory>
<IfModule mime_module>
    TypesConfig /etc/mime.types
    AddType application/x-compress .Z
    AddType application/x-gzip .gz .tgz
    AddType text/html .shtml
    AddOutputFilter INCLUDES .shtml
</IfModule>
AddDefaultCharset UTF-8
<IfModule mime_magic_module>
    MIMEMagicFile conf/magic
</IfModule>
EnableSendfile on
IncludeOptional conf.d/*.conf

------

然後，在目錄中添加 index.html.j2 範本：
清單 5. 創建 index.html.j2 範本
------
[root@workstation-d04e templates]# cat index.html.j2
{{ apache_test_message }} {{ ansible_distribution }} {{ ansible_distribution_version }}  
Current Host: {{ ansible_hostname }} 
Server list: 
{% for host in groups['web'] %}
{{ host }} 
{% endfor %}
------

書寫 Playbook 如下：
清單 6. Playbook 內容
------
[root@workstation-d04e ansible]# cat site.yml
---
- hosts: web
  name: Install the web server and start it
  become: yes
  vars:
    httpd_packages:
      - httpd
      - mod_wsgi
    apache_test_message: This is a test message
    apache_max_keep_alive_requests: 115
 
  tasks:
    - name: Install the apache web server
      yum:
        name: "{{ item }}"
        state: present
      with_items: "{{ httpd_packages }}"
      notify: restart apache service
 
    - name: Generate apache's configuration file from jinga2 template
      template:
        src: templates/httpd.conf.j2
        dest: /etc/httpd/conf/httpd.conf
      notify: restart apache service
 
    - name: Generate a basic homepage from jinga2 template
      template:
        src: templates/index.html.j2
        dest: /var/www/html/index.html
 
    - name: Start the apache web server
      service:
        name: httpd
        state: started
        enabled: yes
 
  handlers:
    - name: restart apache service
      service:
        name: httpd
        state: restarted
        enabled: yes
-----

我們對 Playbook 做簡單的分析：
第一段（3-11 行）：定義了 httpd_packages 變數，並進行賦值：httpd 和 mod_wsgi。
第二段（13-19 行）：調用 yum 模組，安裝 httpd 和 mod_wsgi。
第三段（21-25 行）和第四段（27-30 行）：根據事先定義好的範本，生成 Apache 設定檔和 Homepage。
第五段（32-36 行）：調用 Modules service，啟動 httpd。
在上面的 Playbook 中，還用到了 Handlers 語法，以在變更時運行操作。
Playbooks 有一個可用於回應變化的事件系統。當任務執行結束，
notify（在 Playbook 中的每個任務塊結束時以事件的方式通知 Handlers，從而觸發 handler 中定義的任務。）
會觸發名字為 restart apache service 的 Handlers。
在 Ansible 中，即使多個任務都有 notify 的定義，但一個 Playbook 中，handler 只被觸發一次。
這個 handler 的作用是調用 Module service 重啟 httpd 服務。

接下來，執行寫好的 Playbook，並觀察執行過程。輸出如下：
清單 7. 執行 Playbook
[root@workstation-d04e ansible]# ansible-playbook site.yml
PLAY [Install the web server and start it] ********************************************************
 
TASK [Gathering Facts] ****************************************************************************
ok: [servera.example.com]
 
TASK [Install the apache web server] **************************************************************
changed: [servera.example.com] => (item=[u'httpd', u'mod_wsgi'])
 
TASK [Generate apache's configuration file from jinga2 template] **********************************
changed: [servera.example.com]
 
TASK [Generate a basic homepage from jinga2 template] *********************************************
changed: [servera.example.com]
 
TASK [Start the apache web server] ****************************************************************
changed: [servera.example.com]
 
RUNNING HANDLER [restart apache service] **********************************************************
changed: [servera.example.com]
 
PLAY RECAP ****************************************************************************************
servera.example.com        : ok=6    changed=5    unreachable=0    failed=0
Playbook 執行成功以後，通過 curl 驗證 Apache 的配置。

curl servera.example.com
This is a test message RedHat 7.3
Current Host: servera-d04e
Server list: 
servera.example.com 
==
{{ apache_test_message }} {{ ansible_distribution }} {{ ansible_distribution_version }}  
Current Host: {{ ansible_hostname }} 
Server list: 
{% for host in groups['web'] %}
{{ host }} 
{% endfor %}
==

通過本章，相信您已經瞭解了如何通過 Modules、Roles 來執行簡單的自動化任務。
接下來，我們將介紹如何通過 Ansible 執行較為複雜的自動化任務。