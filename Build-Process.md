Primeiro clone o repositório principal do desenvolvimento.

``` bash
git@github.com:conteumconto/frontend_dev.git
```
Instale as dependências
``` bash
npm i
```
Rode o modo de desenvolvimento do vuejs para testar.
``` bash
npm run dev
```

O projeto está configurado com o ```Webpack``` como module bundler, isso significa que o código deve ser ```compilado``` antes de ser sincronizado com o servidor. Para realizar esta tarefa rode o primeiro passo é criar a pasta destinada a este ao ```código compilado```. Esta pasta deve ficar na raiz do projeto e deve ter o nome de ```dist/```
``` bash
mkdir dist/
cd dist/
```

Agora devemos apontar a diretório ```dist/``` para o repositório(frontend_deploy_dev) destinado ao deploy da aplicação. Isso é necessário uma vez que o código que os desenvolvedores trabalham é diferente do ```código compilado``` de produção, devido a este fato eles existem em repositórios separados
``` bash
git init
git remote add origin git@github.com:conteumconto/frontend_deploy_dev.git
git pull origin master
```

É necessário realizar o pull pois com ele virá o arquivo ```app.js``` responsável por servir a aplicação. Como realizamos o pull a versão do código que esta na pasta ```dist/``` é a ultima versão estável da aplicação, podendo assim não conter a funcionalidade que desejamos ```buildar``` para produção.

Neste ponto começamos o processo de build, ou seja, vamos colocar a nova funcionalidade em produção. Volte a raiz do projeto e rode o comando
``` bash
cd ..
npm run build
```

Após executado o webpack transformou todos os módulos e dependências do projeto em ```static assets``` (js, css, e img) e colocou dentro do diretório ```dist/``` sobrescrevendo e adicionando código se necessário.
Se tudo ocorreu bem pode-se voltar ao diretório "dist/" e testar.
``` bash
cd dist/
npm start
```
Teste em localhost:5000, caso o codigo quebre neste ponto ele fatalmente quebrará em produção, então cuidado, verifique se tudo está realmente bem antes de continuar.

Estamos utilizando o ```heroku``` e ele está configurado para dar deploy automatico na branch master do repositório ```frontend_deploy_dev```. O próximo passo então será commitar as mudanças geradas pelo comando de build e dar push para o repositório.

``` bash
git add .
git commit -m 'stable_versionX'
git push origin master
```