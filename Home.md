
### Instalando o NFS
Comando: #sudo apt-get install nfs-kernel-server

Terminando a instalação dessa forma 
![image](https://github.com/pedroaguiarbs/NFS/assets/97918580/8f4ebaa9-30c1-4323-8abe-28729966a282)

Lembrando que a instalação deve ser feita nas duas máquinas (cliente e servidor) 

### Configuração 
Vamos entrar no modo sudo su para termos permissão de executar os comandos.
Comando: #sudo su

Agora vamos prosseguir

Devemos criar uma pasta que vai ser o nosso ponto de montagem 
Comando: #mkdir /compartilhada

A pasta pode ter qualquer nome, escolherei compartilhada pela função que ela vai desempenhar  

![image](https://github.com/pedroaguiarbs/NFS/assets/97918580/fb73b149-e8e9-4e5f-bf74-c5dc462e3a06)

Criei também uma pasta nfs, para guardar as pastas compartilhadas 

Vamos dar permissão geral 
Comando: #chmod 777 compartilhada 

![image](https://github.com/pedroaguiarbs/NFS/assets/97918580/233c6d5a-9cdb-4148-966f-65e18f624164)

**Observação** Estamos em ambiente acadêmico, a ideia é ser didático, não necessariamente estamos dando um padrão seguro, avalie cada situação de implementação. 

Agora vamos editar o arquivo exports na pasta etc/
Comando: #nano /etc/exports

O arquivo está dessa forma 
![image](https://github.com/pedroaguiarbs/NFS/assets/97918580/155c3bce-0beb-4320-8c81-99d6c00dc0c0)

Nessa arquivo vamos indicar a forma de trabalho da nossa pasta compartilhada.

Escreveremos a seguinte linha:
/home/user/nfs/compartilhada *(rw,sync,no_subtree_check,no_root_squash)

Dessa forma 
![image](https://github.com/pedroaguiarbs/NFS/assets/97918580/6caf2345-583f-456d-a5b1-d0064cce6364)

Isso permitirá leitura e escrita automática na pasta. 

O próximo arquivo é p hosts.deny, onde vamos escrever negações. 
Comando: #nano /etc/hosts.deny 

Escreveremos as seguintes linhas:

portmap: ALL

lockd: ALL

mountd: ALL

rquotad: ALL

Dessa forma 
![image](https://github.com/pedroaguiarbs/NFS/assets/97918580/d8285545-c262-424c-ba3b-9439bb599f40)

Agora vamos dar as liberações no arquivo hosts.allow
Comando: #nano /etc/hosts.allow

Escreveremos as seguintes linhas:

portmap: 192.168.2.0/24

lockd: 192.168.2.0/24

rquotad 192.168.2.0/24

mountd: 192.168.2.0/24
statd: 192.168.2.0/24

Vamos dar a liberação para a nossa faixa de rede. 

Com isso configurado, precisaremos reiniciar o serviço e vamos checar o status também 
Comando: #/etc/init.d/nfs-kernel-server restart
Comando: #/etc/init.d/nfs-kernel-server status

Dessa forma 

![image](https://github.com/pedroaguiarbs/NFS/assets/97918580/b7c85d28-2ad7-4cb4-b31d-74e0c621db15)

Vemos que tudo funciona corretamente. 

Terminamos o lado do servidor. 

### Lado do Cliente 
