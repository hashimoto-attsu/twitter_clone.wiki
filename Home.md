2016/3/5 の勉強会前にやったことメモ

・VagrantとVirtualBox のインスコ
　http://www.oracle.com/technetwork/server-storage/virtualbox/downloads/index.html?ssSourceSiteId=otnjp
　https://www.vagrantup.com/downloads.html

・Hyper-V Stop のインスコ＆実行してHyper-V停止
　http://www.wabiapp.com/HyperVStop/

・管理者権限でPS起動
　vagrant box add twitter_clone .\package.box
　vagrant init twitter_clone

・Vagrantfileの編集
 config.vm.provider "virtualbox" do |vb|
  vb.memory = "1024"
 end

・管理者権限のPSで
　vagrant up

