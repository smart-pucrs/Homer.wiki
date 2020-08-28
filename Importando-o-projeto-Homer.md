# Baixando e configurando projeto

Abra o `Eclipse` e selecione o menu `File/Import`. Na Caixa de diálogo selecione `Git/Projects from Git` e clique em `Next >`.

![](https://github.com/smart-pucrs/Homer/tree/master/resources/images/import1.png)


Selecione a opção `Clone URI` e clique em `Next >` novamente. 

![](Homer/resources/images/import2.png)

Em `URI` coloque o link: https://github.com/smart-pucrs/Homer.git e clique em `Next >`.

![](Homer/resources/images/import3.png)

Selecione `master` e clique em `Next >`. Escolha o diretório onde o projeto será salvo e clique em `Next >`.

![](Homer/resources/images/import4.png)

Clique em `Finish`.

O eclipse pode levar alguns instantes para conseguir sincronizar as dependencias do Gradle, enquanto estiver sincronizando você verá a informação na barra inferior do eclipse. As vezes o projeto não reconhece alguma biblioteca, então para isso pode-se dar um refresh no gradle clicando com o botão direito no projeto Homer após em  `gradle` e `refresh Gradle project`. 

![](Homer/resources/images/refreshgradle.png)
