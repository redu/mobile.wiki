
Nesta página você encontrará todos os passos necessários para rodar uma instância de desenvolvimento do Redu Mobile. 

Para que você consiga rodar um app do Redu Mobile, você precisa primeiro ter uma instância disponível do Redu. Os passos para _subir_ um servidor Redu podem ser encontrados [nesta Wiki](https://github.com/redu/redu/wiki/Redu-Setup).

#Passos no Redu
Após ter um servidor do Redu rodando, você precisará, no Redu server realizar alguns passos.

1. Criar uma conta válida no Redu
2. Confirmar email de cadastro
3. Acessar o Redu (via browser)
4. No Menu da esquerda, ir em **Aplicativos**
5. Criar um novo aplicativo.

_Para fins de desenvolvimento, você pode criar url fictícias, no formato http://dominio.com_

6. Após criar o seu aplicativo na página do Redu, você irá iniciar o processo para executar o Redu Mobile.


#Baixando o Código e Rodando o Redu Mobile
Este tutorial irá guiá-lo para importação na Ferramenta Eclipse.

##1. Clonar Código do Redu Mobile
https://github.com/redu/mobile

Se você deseja contribuir com o projeto, siga os passos disponíveis em: https://github.com/redu/mobile#contributing


##2. Importando o Projeto no Eclipse

2.1. No Eclipse, clique na área do Packager Explorer > Import...

2.2. Selecione a opção _General > Existing Projects into Workspace_ > Next

2.3. Selecione a pasta _mobile_ do projeto clonado do git

2.4. Selecione todos os projetos mostrados na lista

   * redu-android
   * ReduMobile
   * ReduMobile-AndroidPushReference
   * ReduMobile-ViewPagerIndicator
   * ReduMobile-WebCachedImageView 


##3. Atualizando as configurações Android de cada Projeto
É necessário apontar a Biblioteca Android necessária por cada projeto. 
* Em cada um, clique com o botão direito > Properties
* Android > Project Build Target
* Selecione a opção Android X.x, que indicará a versão da biblioteca Android que o projeto utilizará.
Repita o processo para todos os projetos, sempre marcando a mesma versão Android.


##4. Iniciar servidor Redu
https://github.com/redu/redu/wiki/Redu-Setup#iniciando-o-servidor


##5. Alterar arquivo config.xml
* Acesse o Redu Server, onde você criou o aplicativo para seu Redu Mobile.
* Copie a Chave do consumer e o Segredo do consumer
* Acesse, no Eclipse, o arquivo: ReduMobile/res/values/config.xml
* Substitua o valor da string `CONSUMER_KEY` pelo valor _Chave do Consumer_ adquirido
* Substitua o valor da string `CONSUMER_SECRET_KEY` pelo valor _Segredo do Consumer_ adquirido


##6. Atualize o projeto ReduMobile
Será necessário identificar os projetos subjacentes nesse projeto.
* Em ReduMobile, clique com o botão direito > Properties > Android
* No espaço _Library_ deixe o checkbox _Is Library_ desmarcado
* Adicione os outros 4 projetos disponíveis: redu-android, ReduMobile-AndroidPushReference, ReduMobile-ViewPagerIndicator, ReduMobile-WebCachedImageView 


##6. Portar aplicativo para Dispositivo Mobile
O último passo, necessita que você conecte um dispositivo Android no seu computador, via USB. 

* Clique com o botão direito em ReduMovile > Run As > Android Aplication
* No seu dispositivo Android, acesse com o usuário e senha criados no Redu Servidor

#\o/