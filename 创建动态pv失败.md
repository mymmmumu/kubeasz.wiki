需要修改/etc/ansible/roles/cluster-storage/cluster-storage.yml配置，或者在hosts中增加deploy分类

- hosts: "{{ groups['kube-master'][0] }}"
  roles:
  - cluster-storage
