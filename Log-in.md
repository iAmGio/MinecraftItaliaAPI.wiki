Per effettuare il log-in con un utente all'interno dell'API, si userà `User#login(String)` e la classe `Login`.  
Il primo metodo prenderà in parametro la password dell'utente come Stringa. Una volta chiamato, il metodo ritornerà un'istanza di `Login`.  
In questa classe possiamo trovare i seguenti metodi:  
```java
boolean isInvalid()
```
che ritornerà `true` se la password sarà errata;

```java
boolean has2FA()
```
che ritornerà `true` se è necessario un codice di autenticazione;

```java
void applyAuthenticationCode(String code) throws MinecraftItaliaException
```
che applicherà il codice di autenticazione. Lancerà un'eccezione se il codice non è richiesto;


```java
LoggedUser complete() throws MinecraftItaliaException
```
che ritornerà l'utente loggato o lancerà un'eccezione se il log-in è errato;  
  
  
  
Dunque, un buon codice per effettuare il log-in sarà questo:
```java
User user = ...;
Login login = user.login("mypsw");
if(login.has2FA) {
    login.applyAuthenticationCode("mycode");
} else if(login.isInvalid()) {
    System.err.println("Password non valida!");
    return;
}
LoggedUser logged = login.complete();
```