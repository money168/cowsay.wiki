在自動化的場景中，我們通常會遇到較為複雜的場景，而不是簡單在一個系統上部署或配置一個服務元件。
接下來，我們通過 Ansible 執行一個較為複雜的自動化任務——部署一個三層應用，
其中包括：一個前端（HAproxy）、兩個 app 伺服器（Tomcat）、一個資料庫（Postgresql）。架構圖如下：

第一步，編寫 Playbook
由於本案例較為複雜，為了增加 Playbook 的可讀性、可重複利用性，
我用三個 Roles 完成安裝配置 HAproxy、Tomcat 和 Postgres，
然後用一個主 Playbook 調用這個三個 Roles。
清單 8 中，我們先定義整個自動化任務的主 playbook：main.yml：
清單 8. 書寫主 Playbook
------
[root@bastion 3tier-good]# cat main.yml
---
# Setup front-end load balancer tier
 
- name: setup load-balancer tier
  hosts: frontends
  become: yes
  roles:
    - {name: base-config, tags: base-config}
    - {name: lb-tier, tags: [lbs, haproxy]}
 
# Setup application servers tier
 
- name: setup app tier
  hosts: apps
  become: yes
  gather_facts: false
  roles:
    - {name: base-config, tags: base-config}
    - {name: app-tier, tags: [apps, tomcat]}
 
# Setup database tier
 
- name: setup database tier
  become: yes
  hosts: appdbs
  roles:
    - {name: base-config, tags: base-config}
    - {name: geerlingguy.postgresql, tags: [dbs, postgres]}
	
------	
接下來，書寫三個 Roles。由於篇幅有限，僅以配置 load-balancer tier Roles 為例進行分析。

在 frontends group 的主機上，執行兩個 Roles：base-config 和 lb-tier。
我們可以查看這兩個 Roles 的具體內容。先查看 base-config 的目錄結構：
圖 14. base-config 的目錄結構
tasks--main.yml
template--index.html.j2
        --repos_template.j2
vars--main.yml

查看 tasks 下的 main.yaml:
清單 9. 查看 base-config 的 main.yml
------
--- 

    # Initial, common, system setup steps
     
    - name: enable sudo without tty for some ansible commands
    replace:
    path: /etc/sudoers
    regexp: '^Defaults\s*requiretty'
    replace: 'Defaults  !requiretty'
    backup: yes
     
    - name: enable repos
    template:
    src: repos_template.j2
    dest: /etc/yum.repos.d/open_three-tier-app.repo
    mode: 0644
     
    #- name: setup hostname
    #  hostname:
    #    name: "{{ inventory_hostname }}"
     
    - name: install base tools and packages
    yum:
    name: "{{ item }}"
    state: latest
    with_items:
    - httpie
    - python-pip
------
上面 Playbook 執行的操作如下：
替換檔內容：
將 /etc/sudoers 文件中的 ^Defaults\s*requiretty 替換為 Defaults !requiretty。
enable repos：
將./templates/repos_template.j2 檔拷貝到 /etc/yum.repos.d/open_three-tier-app.repo。
設置主機名稱：
將主機名稱設置成 inventory_hostname 變數的賦值。
安裝 HTTP 和 python-pip。

接下來，我們查看 lb-tier 的目錄結構：
圖 15. lb-tier 的目錄結構
handlers--main.yml
meta--main.yml
tasks--main.yml
templates--haproxy.cfg.j2
vars--main.yml

查看 tasks 目錄下的 main.yml:
清單 10. 查看 lb-tier 的 main.yml
------
---
 
- name: install {{ payload }}
  yum:
    name: "{{ payload }}"
    state: latest
 
- name: enable {{ payload }} at boot
  service:
    name: "{{ payload }}"
    enabled: yes
 
- name: configure haproxy to load balance over app servers
  template:
    src: haproxy.cfg.j2
    dest: /etc/haproxy/haproxy.cfg
    mode: 0644
 
- name: start {{ payload }}
  service:
    name: "{{ payload }}"
state: restarted
------
上面的 Playbook 完成的任務：
安裝、配置、設置開機啟動一個變數 {{ payload }} 定義的服務。
通過將 ./templates/haproxy.cfg.j2 拷貝到 /etc/haproxy/haproxy.cfg，配置 HAproxy 以便兩個 app 伺服器可以實現負載均衡。
重啟變數 {{ payload }} 定義的服務
查看./vars/main.yml 的內容，可以看到變數{{ payload }}的賦值為 haproxy。
清單 11. 查看 lb-tier 的環境變數
------
[root@bastion vars]# cat main.yml
payload: haproxy
------
所以，lb-tier Roles 執行的任務就是安裝、配置、啟動 HAproxy 服務。


第二步，執行 Playbook
接下來，我們執行 Playbook，首先確認相關節點可以和 Ansible 正常通信：
圖 16. 確認 Ansible 與被管節點之間正常通信

接下來，執行 Playbook，由於篇幅有限我們只列出前端配置部分的關鍵日誌：
清單 12. 執行主 Playbook
[root@bastion 3tier-good]# ansible-playbook -i /etc/ansible/hosts main.yml
 
PLAY [setup load-balancer tier] ************************************************
 
TASK [Gathering Facts] *********************************************************
ok: [frontend1.cefe.internal]
 
TASK [base-config : enable sudo without tty for some ansible commands] *********
ok: [frontend1.cefe.internal]
 
TASK [base-config : enable repos] **********************************************
changed: [frontend1.cefe.internal]
 
TASK [base-config : install base tools and packages] ***************************
[DEPRECATION WARNING]: Invoking "yum" only once while using a loop via
squash_actions is deprecated. Instead of using a loop to supply multiple items
and specifying `name: "{{ item }}"`, please use `name: ['httpie', 'python-
pip']` and remove the loop. This feature will be removed in version 2.11.
Deprecation warnings can be disabled by setting deprecation_warnings=False in
ansible.cfg.
changed: [frontend1.cefe.internal] => (item=[u'httpie', u'python-pip'])
 
 
PLAY RECAP *********************************************************************
app1.cefe.internal         : ok=8    changed=7    unreachable=0    failed=0
app2.cefe.internal         : ok=8    changed=7    unreachable=0    failed=0
appdb1.cefe.internal       : ok=26   changed=13   unreachable=0    failed=0
frontend1.cefe.internal    : ok=8    changed=6    unreachable=0    failed=0
可以看到任務的執行邏輯與我們前文介紹的內容是一致的。


至此，我們實現了通過 Ansible 部署一個三層應用的工作。


https://www.ibm.com/developerworks/cn/opensource/os-using-ansible-for-data-center-it-automation/index.html

