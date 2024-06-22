# NFS

## 1. Introdução

Um serviço NFS (Network File System) é um protocolo padrão utilizado para compartilhamento de arquivos em redes de computadores. Ele permite que um sistema operacional cliente acesse arquivos que estão armazenados em servidores remotos como se estivessem localmente disponíveis. Em resumo, o NFS facilita o compartilhamento de arquivos entre sistemas na rede, permitindo colaboração e acesso eficiente aos dados, seja em ambientes domésticos ou empresariais. Nesse projeto, vamos realizar a configuração de um Servidor e Cliente NFS. O servidor será montado em uma distribuição Linux Ubuntu 22.04 e o cliente em uma distribuição Linux chamada Pop OS. 

O trabalho em um primeiro momento estava sendo devolvido em dupla. Porém, enfrentamos diversos problemas ao tentar conectar o Cliente e o Servidor em redes diferentes, o que estava “prendendo” bastante o andamento da atividade. Por conta disso, o tutorial a seguir será totalmente feito no meu computador. Onde o Servidor é um subsistema Linux da minha máquina Principal, e o cliente é uma máquina virtual. Dito isso, vamos lá?!

---

## 2. Configurando o Servidor NFS

1. Primeiro vamos fazer a instalação e configuração dos pacotes necessários. Vamos instalar o pacote `nfs-kernel-server`. Mas antes, é sempre bom atualizar os pacotes da própria máquina.

```bash
sudo apt update
sudo apt install nfs-kernel-server
```

1. Crie um diretório de compartilhamento para o servidor

```bash
sudo mkdir -p /mnt/sharefolder
```

1. Mude a propriedade do diretório para `nobody:nogroup`, já que o NFS traduz operações de root para essas credenciais por segurança:

```bash
sudo chown nobody:nogroup /mnt/sharefolder
```

1. Abra o arquivo `/etc/exports` para configurar o compartilhamento:

```bash
sudo nano /etc/exports
```

1. Adicione a seguinte linha para compartilhar o diretório, substituindo `192.168.245.128` pelo IP do cliente:

```bash
/mnt/sharefolder *(rw,sync,no_subtree_check)
```
<img src="https://github.com/pedroaguiarbs/NFS/assets/68868816/7dfb02b1-3ce5-4bdb-a441-9de1c1882960" height="450px">

1. Agora, vamos alterar o arquivo hosts.deny com o comando abaixo. Fazendo isso, vamos escrever as negações do arquivo.

```bash
sudo nano /etc/hosts.deny
```
<img src="https://github.com/pedroaguiarbs/NFS/assets/68868816/27b877c6-9377-40c8-ab2f-b1affc5f8043" height="450px">

1. Com o comando abaixo no arquivo hosts.allow, vamos escrever as linhas abaixo

```bash
sudo nano /etc/hosts.allow
```
<img src="https://github.com/pedroaguiarbs/NFS/assets/68868816/3c387a97-86ba-414d-9d42-d8d7d5d8d7ea" height="450px">

1. Agora, basta reiniciarmos os serviço do NFS e verficarmos o seu status. Vamos fazer isso com os seguintes comandos:

```bash
sudo /etc/init.d/nfs-kernel-server restart
sudo /etc/init.d/nfs-kernel-server status
```

<img src="https://github.com/pedroaguiarbs/NFS/assets/68868816/d24ea779-d536-4edb-a270-9699fd1e91bf" height="450px">

Assim finalizamos as configurações do lado do Servidor. Vamos agora configurar o Cliente.

---

## 3. Configurando o Cliente NFS

1. Primeiro vamos fazer a instalação e configuração dos pacotes necessários. Vamos instalar o pacote `nfs-common`. Mas antes, é sempre bom atualizar os pacotes da própria máquina.

```bash
sudo apt update
sudo apt install nfs-common
```

1. Em seguida, basta colocar comando abaixo para montar o compartilhamento do NFS entre o cliente e o servidor. 

```bash
sudo mount 172.25.124.104:/mnt/sharefolder /mnt/sharefolder
```
<img src="https://github.com/pedroaguiarbs/NFS/assets/68868816/3469aa1e-20cd-41fd-8d35-97901383865b" height="450px">

Esse comando tem particularidades que variam de máquina para máquina. No meu caso cabe algumas explicações:

1. 172.25.124.104 :  Esse é o IP do meu servidor
2. :/mnt/sharefolder : Esse é o caminho do diretorio criado no Servidor no qual estamos usando para fazer o compartilhamento
3. /mnt/sharefolder : Foi o diretorio que eu criei na minha máquina que também será compartilhado. Por motivos de praticidade, os nomeei de forma igual para que ficasse mais fácil.

Pronto. Temos uma comunicação montada entre a o Servidor e o Cliente NFS.

---

## 4. Testes de Compartilhamento

Com a montagem feita com sucesso, vamos agora testar de fato se a conexão entre eles é perceptível. Vamos fazer isso encaminhando arquivos de diferentes tamanho do Cliente para o Servidor.

1. Depois de montado, vamos entrar no diretorio de compartilhamento

```bash
cd /mnt/sharefolder
```

1. A seguir, voce pode colar os comandos abaixo que cada um deles correspondem a criação de diferentes tamanhos de arquivo.

```bash
# Criando arquivos de tamanhos distintos
dd if=/dev/zero of=arquivo_1MB bs=1M count=1
dd if=/dev/zero of=arquivo_10MB bs=10M count=1
dd if=/dev/zero of=arquivo_50MB bs=50M count=1
dd if=/dev/zero of=arquivo_100MB bs=100M count=1
dd if=/dev/zero of=arquivo_1GB bs=1G count=1
dd if=/dev/zero of=arquivo_5GB bs=1G count=5
dd if=/dev/zero of=arquivo_10GB bs=1G count=10
```

1. A partir de agora é esperar a criação deles.

<img src="https://github.com/pedroaguiarbs/NFS/assets/68868816/679dd732-a141-443a-9eb7-343b1c0f211d" height="450px">

Podemos verficar que todos eles estão sendo devidamente enviados ao servidor como mostra o print a seguir:

<img src="https://github.com/pedroaguiarbs/NFS/assets/68868816/c2b1491e-5d45-4dd5-ae5d-ae2c673eda09" height="450px">

## 5. Conclusão

Neste trabalho, explorei a implementação e configuração de um sistema de arquivos compartilhado utilizando o protocolo NFS (Network File System). Através deste projeto, pude não apenas entender os fundamentos teóricos por trás do NFS, mas também aplicar esse conhecimento na prática, configurando tanto o servidor quanto o cliente para estabelecer uma comunicação eficiente. Durante o processo, foi essencial garantir que as configurações de permissões e firewall estivessem corretas para facilitar o acesso e a transferência de arquivos entre os sistemas.

Ao subir arquivos de diferentes tamanhos no sistema compartilhado, pude testar a robustez e a eficiência do NFS em lidar com uma variedade de cargas de trabalho. Desde pequenos documentos até grandes conjuntos de dados, a implementação mostrou-se capaz de suportar operações de leitura e escrita de forma consistente. Esses testes não apenas validaram a funcionalidade do NFS, mas também destacaram a importância de otimizar configurações e recursos para garantir um desempenho ideal do sistema em ambientes de produção.

Em resumo, esta experiência proporcionou uma compreensão mais profunda das tecnologias de compartilhamento de arquivos em rede e a habilidade de configurar e administrar um ambiente NFS funcional. Além de desenvolver habilidades técnicas valiosas, o projeto demonstrou a aplicação prática dos conceitos estudados, preparando-me melhor para enfrentar desafios futuros na administração de sistemas e redes.