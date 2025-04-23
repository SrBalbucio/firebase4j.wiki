Nesta Wiki não detalharei como criar um projeto ou conta no Firebase, pois a própria documentação oficial e tutoriais internet a fora já suprem essa necessidade. Portanto tenha isso como etapa inicial, ter um projeto criado e configurado.

## Crie as credenciais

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