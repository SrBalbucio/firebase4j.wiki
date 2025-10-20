Nesta Wiki não detalharei como criar um projeto ou conta no Firebase, pois a própria documentação oficial e tutoriais internet a fora já suprem essa necessidade. Portanto tenha isso como etapa inicial, ter um projeto criado e configurado.

## Importe o Firebase4J

O Firebase4J está disponível no Maven Repository da HyperPowered, [clique aqui para importar](https://maven.dev.hyperpowered.net/#/releases/balbucio/org/firebase4j/firebase4j).

> ATENÇÃO! É necessário adicionar o repository da HyperPowered no projeto, caso contrário o artefato não será encontrado.

## Encontrando as credenciais

Antes de criar o ``FirebaseOptions`` você deve criar um arquivo com as credenciais públicas que seu aplicativo irá utilizar para se comunicar com o Firebase. Essas credenciais devem ser salvas em um JSON dentro do classpath ou em um arquivo.

As credenciais podem ser encontradas nas configurações do projeto:

<img src="https://github.com/user-attachments/assets/5d2f5937-73c0-43df-8de1-b89c95c3a792" width="320">

Além das informações que o próprio Firebase provê, você pode adicionar estas informações também:
- ``emailTest`` determina o email de teste (por padrão: dev65@dev.com)

## Criando o Options
Agora basta você criar uma instância do FirebaseOptions para começar a utilizar os outros serviços.

```java
FirebaseOptions options = FirebaseOptions.fromJsonFile(new File("test-credentials.json"));
FirebaseOptions options = FirebaseOptions.fromJSON(new JSONObject()...);
FirebaseOptions options = FirebaseOptions.fromClasspath("/crendentials.json");
```

## Adicionando Persistência
Por padrão o Firebase4J **NÃO TEM PERSISTÊNCIA DE DADOS**, nenhum usuário é mantido logado, nenhum dado é cacheado e nenhum documento é salvo para uso offline posterior.

Se você deseja manter essas informações salvas você precisa escolher um provedor de persistência. Atualmente temos apenas duas opções:
- ``FilePersistent`` provê armazenamento por meio de um arquivo JSON.
- ``MVStorePersistent`` provê armazenamento por meio de um banco de dados do MVStore (em desenvolvimento).

> Por enquanto nenhuma das opções suporta o Offline-first ou o cacheamento de dados.

Para ativar a persistência de dados:
```java
options.setPersistent(new FilePersistent(new File("firebase.persistent")));
```

## Adicionando suporte ao SDK Admin
O Firebase Admin SDK oficial para Java não contém algumas funções e no firebase4j eu decidi dar suporte as que eu acho mais interessante ou necessária. Conforme elas forem sendo adicionadas no oficial, eu vou deixando de dar suporte aqui. Obviamente as funções para o SDK Admin não devem ser utilizadas nas aplicações distribuíveis para usuários finais.

Antes de qualquer coisa, você deve ter acesso a credenciais de serviço com suporte ao escopo do Firebase. 
Você pode acessar as ``configurações do projeto`` e ir em ``contas de serviço`` para ter acesso as credenciais geradas pelo próprio Firebase.

Com as credenciais em mãos, adicione ao seu código de inicialização do ``FirebaseOptions``:
```java
options.withServiceAccount(new File("service-account.json"));
options.withServiceAccount(new JSONObject()...);
options.withServiceAccount(stream: InputStream);
```

Agora você já pode utilizar funções do Admin SDK.
