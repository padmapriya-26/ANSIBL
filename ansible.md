#we have adhoc commands and playbook option
in adhoc commands
 -ansible -b -i inv -m apt -a "name = apache2 state = present update_cache=yes" all

 #playbooks are expressed in yaml structure

 ---
 - name: <name of the play>
   become:true
   hosts: <which hosts this playbook has to be executed on>
   tasks:
   -name: <name of the task>
     <module_name>:
       <module_parameter-1>: <value-1>
       <module_parameter-2>: <value-2>
       ....
       state: <present/absent>