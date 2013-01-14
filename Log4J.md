# Log4J : logging pour Java

[Log4J](https://logging.apache.org/log4j/1.2/) est une librairie de logging pour Java développée par Apache. Massivement utilisé, Log4J est souvent combiné avec [SLF4J](http://www.slf4j.org/), une façade pour différentes librairies de logging qui permet de pouvoir combiner les logs quand des librairies d'un même projet produisent leurs logs différemment.

## Installation ##

Pour pouvoir utiliser Log4J dans un projet, il suffit d'inclure son archive JAR dans le classpath et de créer un fichier de configuration, lui aussi dans le classpath, `log4j.xml` ou `log4j.properties`.

## Configuration ##

Le fichier de configuration de Log4J permet de spécifier différentes techniques de logging, appelées _appenders_, et différents regroupements de logs, appelés _loggers_.

Par exemple, on peut créer un appender qui va ajouter tous les logs dans un fichier renouvelé chaque jour :

```xml

   <appender name="defaultFileLog" class="org.apache.log4j.DailyRollingFileAppender">
     <param name="file" value="./log/complex.log"/>

     <layout class="org.apache.log4j.PatternLayout">
       <param name="conversionPattern" value="%d{ISO8601}|%-5p|%X{Timer}|%X{User}|%X{Path}|%c{1}|%m%n"/>
     </layout>
   </appender>

```

Les loggers peuvent ensuite faire appel à un ou plusieurs appenders.

```xml

  <logger name="com.github.masalthunlass.complex.test">
    <level value="info"/>
    <appender-ref ref="defaultConsoleLog"/>
  </logger>

  <root>
    <level value="info"/>
    <appender-ref ref="defaultFileLog"/>
  </root>
```

Ici, le logger par défaut utilise un fichier de logs alors que le logger de tests utilise un appender sur la console.

## Utilisation ##

Pour utiliser le logging dans une classe donnée, on lui définit habituellement un attribut statique.

```java
private static Logger LOG = Logger.getLogger(MaClasse.class);
```

Reste ensuite à appeler `LOG.info("message")`, `LOG.fatal("message")` ou encore `LOG.debug("message")`.