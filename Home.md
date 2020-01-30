# PROYECTO INTEGRADOR DE SABERES
###  **Integrantes**: Diana Serrano - Israel Tapia

## Problemática
Este proyecto busca que los estudiantes de las asignaturas de Fundamentos de Base de Datos y Programación Funcional y Reactiva demuestren lo que han aprendido durante todo el ciclo académico octubre 2019 - febrero 2020 para de esta manera poner en práctica sus nuevos conocimientos en estas áreas.
 Las cuales son fundamentales en la carrera de ciencias de la computación ya que son sus bases por ende la realización de este proyecto es de suma importancia, para esto se ha dado una dataSet a cada grupo con información de Twitter una plataforma virtual que permite a los usuarios una comunicación bidireccional y compartir información de diverso tipo de forma rápida.

## Objetivos
### General
* Realizar un análisis exploratorio de datos a un data set
### Específico
* Utilizar conceptos de programación funcional para realizar análisis exploratorio de datos. 
* Construir un conjunto de visualizaciones que permitan ver el resultado de los análisis realizados


## Metodología
Formamos grupos de dos personas. A cada grupo se nos asignó un dataset que analizar y cumplir con los resultados esperados. 
El control de versiones y documentación lo llevaremos a través de GitHub y su wiki respectivamente. 
Para ello, él docente creará una tarea grupal a través de GitClassroom (http://classroom.github.com).
Un miembro, de los grupos que se crearon previamente en clases, agregará a su compañero y a los docentes de Fundamentos de base de datos y Programación funcional y reactiva.

## Introducción 

El análisis exploratorio de datos (EDA por sus siglas en inglés) es un enfoque para analizar conjuntos de datos (datasets) que permite resumir sus características principales, a menudo utilizando métodos de visualización de datos.

El EDA se debe realizar utilizando estadística descriptiva e inferencial, así como también utilizando correlación entre variables. Los resultados del EDA se deben visualizar utilizando la herramienta Vega-Lite (https://vega.github.io/vega-lite/). Para facilidad se sugiere que por cada análisis se cree una visualización independiente y no se trate de crear un sitio Web con todas las visualizaciones.

El dataset que se debe analizar está formado por información que proviene de la red social Twitter, es decir se trata de un conjunto de Tweets (el detalle del dataset lo encontrarán más adelante). Esta información se extrajo utilizando el API de búsqueda de Twitter, a través de la herramienta TAGS (https://tags.hawksey.info).

IntelliJ un entorno de desarrollo integrado para el desarrollo de programas informáticos fue otro   recurso  que se utilizó para la realización de las consultas  basándonos  más a la rama de programación funcional    ya que  con este entorno se pueden usar varios lenguajes entre ellos escala que   fue el utilizado en este caso   por motivo de que este lenguaje de programación multiparadigma  esta diseñado para expresar  patrones de programación de forma elegante, concisa y de  tipado seguro  además de ser un lenguaje mas orientado a objetos y a funcional.

## Solución
El dataset que nos fue entregado es un archivo separado por comas que posee 18 columnas. La descripción de cada columna es la siguiente:

El dataset con el que deben trabajar contiene información acerca de la iniciativa de la Naciones Unidas denominada Objetivos de Desarrollo Sostenible ODS (https://www.un.org/ sustainabledevelopment/es/objetivos-de-desarrollo-sostenible/). La información en su mayoría se encuentra en español y corresponde a una recolección hecha en el mes de marzo de 2019.

Para empezar a desarrollar el proyecto necesitaremos ciertas herramientas como son:
*Un entorno de desarrollo inteligente para trabajar con el lenguaje de programación [escala](https://www.scala-lang.org/), en este caso usaremos [intelligentj](https://www.jetbrains.com/es-es/idea/)
* Un entorno de desarrollo inteligente para trabajar con [html](https://developer.mozilla.org/es/docs/Web/HTML), [css](https://www.w3schools.com/css/), [vegaLite](https://vega.github.io/vega-lite-v1/tutorials/getting_started.html) y [javascript](https://developer.mozilla.org/es/docs/Web/JavaScript), además el entorno deberá de ser capaz de montar un servidor local para la elaboración de los gráficos, en este caso usaremos [webStorm](https://www.jetbrains.com/es-es/webstorm/) un controlador de versiones de código donde subir los avances que realicemos clase a clase, en este caso usaremos una aplicación para desarrollar gráficos usando los archivos csv para posteriormente implementarlas en una página web html, en este caso usaremos vegaLite.

### Resultados esperados
Como resultado se espera que se genere como mínimo los siguientes análisis con sus respectivas visualizaciones:
 1. Número de Tweets y ReTweets por día.	
 2. Número de Tweets y ReTweets por hora.
 3. Aplicaciones más utilizadas para publicar Tweets.
 4. Distribución de Hashtags
 5. Distribución de menciones.
 6. Distribución de URLs
 7. Distribución de media.
 8. ¿Existe una correlación entre el número de amigos y la cantidad de seguidores?
 9. El comportamiento de los usuarios. Por cada usuario se debe presentar: la cantidad de seguidores y de amigos, también 
    el número de Tweets y re-tweets. 
 10. Cuántas veces se ha mencionado a un usuario.

### Solución en programación funcional 
Una vez analizado y respaldado el dataSet lo procedemos a importar en un archivo Excel para su mayor comprensión, una vez analizado el dataSet observamos que tiene alrededor de 18000 tweets en el documento así que procedimos a analizar la información en Scala atreves de “intelli J”, dado que Scala normalmente no posee una librería para leer archivos csv, decidimos usar una librería externa llamada [Kantan](https://www.kantansoftware.com/about-us/).
Ya instalado Kantan procedemos a importar las librerías necesarias para proceder a realizar las consultas y la creación de archivos con los resultados de las mismas
```scala
- import kantan.csv._
- import kantan.csv.ops._
- import kantan.csv.generic._
- import kantan.csv.java8.localDateTimeDecoder
- import java.io.File // Esta librería nos sirve para la lectura y escritura de los archivos csv.
- import java.time.LocalDateTime // Esta librería nos sirve para facilitar el trabajo de las fechas en los archivos csv.
- import java.time.format.DateTimeFormatter // Esta es una librería complementaria a la anterior.
- import scala.collection.immutable.ListMap // Esta nos provee  la herramienta “listMap” para el filtrado de los datos //Ahora procedemos a escribir el código para leer el archivo csv entregado y transformarlo a una lista, como es lo //siguiente
- import upickle.default._
- import scala.util.Try
- import scala.util.Success
- import scala.util.Failure
```
```scala
val path2DataFile = "/Users/ods_1_1.csv” // ruta del archive que se quiere leer.
val formatDateTime = DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm:ss") 
```
clase con los atributos que vienen a representar la información del tweet.
```scala
case class Tweet (                      
                  idStr: String,
                  fromUser: String, 
                  text: String,
                  createdAt: String,
                  time: LocalDateTime,
                  geoCoordinates: String,
                  userLang: String,
                  inReply2UserId: String,
                  inReply2ScreenName: String,
                  fromUserId: String,
                  inReply2StatusId: String,
                  source: String,
                  profileImageURL: String,
                  userFollowersCount: Either [String, Int],
                  userFriendsCount: Either [String, Int],
                  userLocation: String,
                  statusURL: String,
                  entitiesURL: String
                )
implicit val decoder: CellDecoder[LocalDateTime] = localDateTimeDecoder(formatDateTime)//creación de la variable que contendrá la fecha y hora para el atributo time)
val dataSource = new File(path2DataFile).readCsv[List, Tweet](rfc.withHeader)//variable que contendrá a dirección del archivo csv
val values = dataSource.collect({case Right(tweet) => tweet})//Lista con todos los tweets. Se selecciona como right solo a los tweets que son válidos o que están bien estructurados y los que no quedarían como left y la variable ya no los toma en cuenta
```

La primera consulta que se nos pide es:

* Número de Tweets y ReTweets por día. => para realizar esta consulta primero debemos diferenciar entre tweets y retweets, en la data entregada esta diferencia se aprecia que en la columna Text, un tweet normal empieza directamente por el contenido del tweet en sí, y cuando un tweet es un ReTweet empieza con RT antes del texto, por lo que debemos de pasar esta condición a la consulta, quedando el código de la siguiente manera: 

```scala
val filterTable = values.filter(x=> x.text.startsWith("RT"))//en esta línea de código lo que hacemos es filtrar la tabla values para obtener una lista  solo con los tweets que empiecen con rt es decir los Re tweets. 
val filterTable2 = values.filterNot(x=> x.text.startsWith("RT"))//en esta línea de código lo que hacemos es filtrar la tabla values para obtener una lista  solo con los tweets que no empiecen con rt es decir los tweets.
def tweet_rtweet_dia(ffData: List[Tuple3[Int,String,String]],isRTweet:Boolean):Int ={ //aquí lo que hacemos es definir la función que nos dirá cuantos tweets y Re tweets tiene una tupla de 3 , como podemos ver el método recibe una lista de tuplas cuyos datos son (entero, cadena, cadena), adicionalmente también recibe un dato booleano, finalmente el método devolverá un entero

  val countersList = ffData.map(t3 => (t3._2,t3._3))//aquí el método crea una nueva tupla con dos valores de la tupla que recibe como argumento  
  if(isRTweet)//aquí el método analiza el segundo argumento cuando es verdadero 
    (countersList.flatMap(t2 => List(t2._1)).filter(x=>x.startsWith("RT"))).length//utilizamos un flatMap para eliminar la lista de listas que tiene el archivo y con esa información ya separada la volvemos a hacer en una lista, tendríamos como resultado una sola lista con todos los tweets de esta persona, ahora filtraremos solo los que empiezan con rt es decir los que son Re tweet y obtenemos cantidad de elementos  con la función .length, con esto la función devolvería  el número de re tweets. 
  else //condición para los tweets
    (countersList.flatMap(t2 => List(t2._2)).filterNot(x=>x.startsWith("RT"))).length //=> al igual que en la consulta anterior utilizamos un flatMap para eliminar la lista de listas que tiene el archivo y con esa información ya separada la volvemos a hacer en una lista, tendríamos como resultado una sola lista con todos los tweets de esta persona, ahora filtraremos solo los que no empiezan con rt es decir los que son tweet y obtenemos cantidad de elementos  con la función .length, con esto la función devolvería  el número de tweets.
}
val tweets_dia = values.map(tweet => (tweet.time.getDayOfMonth,tweet.text,tweet.text)).
  groupBy(_._1).map(kv=>(kv._1, tweet_rtweet_dia(kv._2,true),tweet_rtweet_dia(kv._2, false))) //=> aquí lo que hacemos es crear la variable tweets_dia que seria en si ya la primera consulta, esta variable toma el valor al usar la función map sobre la variable values, que contiene toda la información, con la función map recorremos los valores y creamos una nueva tupla de 3 (con los elementos día del mes, tweet_text y tweet_text) , ahora a esta tupla le aplicamos  la función groupBy (que sirve para agrupar los datos de una lista según un criterio establecido), agrupamos según el primer elemento de la lista que seria el día del mes y obtenemos una lista de listas teniendo un entero con el día del mes y una tupla con el día del mes y el texto de los tweets que tiene ese día y que además tiene los elementos que necesita recibir el método que establecimos arriba  , ahora recorremos esta nueva lista y crearemos una nueva tupla de 3 cuyo primer parámetro es el día en que se publicó el tweet es decir la primera columna , el segundo parámetro llamara a la función “tweet_rtweet_dia”  y enviara a esta como argumentos la lista de listas es decir la segunda columna  y enviara el booleano true para que nos devuelva el número de Re tweets, el tercer parámetro llamara a la función “tweet_rtweet_dia”  y enviara a esta como argumentos la lista de listas es decir la segunda columna  y enviara el booleano false para que nos devuelva el número de tweets

```

```scala
//escribir primera conslta
val out = java.io.File.createTempFile("activeDays.csv","csv") //creamos archivo temporal  y damos el nombre del archivo y la extensión
val writer = out.asCsvWriter[(Int,Int,Int)](rfc.withHeader("day","tweets","retweets")) // inicializamos el método de escritura  y ponemos el tipo de dato que se imprimirla y el encabezado que queremos por columna
tweets_dia.foreach(writer.write(_)) //escribimos la variable que contiene nuestra consulta y usamos la función foreach para escribirla
writer.close() //escribimos la variable que contiene nuestra consulta y usamos la función foreach para escribirla

```
![ñ](https://github.com/functional-programming-utpl-cc/proyectointegrador-valarmorghulis/blob/master/Imag1.png)

Segunda consulta:
* Número de Tweets y ReTweets por hora
```scala
def tweet_rtweet_hora(ffData: List[Tuple3[Int,String,String]],isRTweet:Boolean):Int ={//=> aquí lo que hacemos es definir un método similar al de la consulta anterior, la función que nos dirá cuántos tweets y Re tweets tiene una tupla de 3, como podemos ver el método recibe una lista de tuplas cuyos datos son (entero, cadena, cadena), adicionalmente también recibe un dato booleano, finalmente el método devolverá un entero

  val countersList = ffData.map(t3 => (t3._2,t3._3)) //aquí el método crea una nueva tupla con dos valores de la tupla que recibe como argumento  
  if(isRTweet) //aquí el método analiza el segundo argumento cuando es verdadero
    (countersList.flatMap(t2 => List(t2._1)).filter(x=>x.startsWith("RT"))).length //utilizamos un flatMap para eliminar la lista de listas que tiene el archivo y con esa información ya separada la volvemos a hacer en una lista, tendríamos como resultado una sola lista con todos los tweets de esta persona, ahora filtraremos solo los que empiezan con rt es decir los que son Re tweet y obtenemos cantidad de elementos  con la función .length, con esto la función devolvería  el número de re tweets
  else //condición para los tweets
    (countersList.flatMap(t2 => List(t2._2)).filterNot(x=>x.startsWith("RT"))).length //al igual que en la consulta anterior utilizamos un flatMap para eliminar la lista de listas que tiene el archivo y con esa información ya separada la volvemos a hacer en una lista, tendríamos como resultado una sola lista con todos los tweets de esta persona, ahora filtraremos solo los que no empiezan con rt es decir los que son tweet y obtenemos cantidad de elementos  con la función .length, con esto la función devolvería  el número de tweets
}
val tweets_hora = values.map(tweet => (tweet.time.getHour,tweet.text,tweet.text)).
  groupBy(_._1).map(kv=>(kv._1, tweet_rtweet_dia(kv._2,true),tweet_rtweet_dia(kv._2, false)))//aquí lo que hacemos es crear la variable tweets_dia que seria en si ya la primera consulta, esta variable toma el valor al usar la función map sobre la variable values, que contiene toda la información, con la función map recorremos los valores y creamos una nueva tupla de 3 (con los elementos día del mes, tweet_text y tweet_text) , ahora a esta tupla le aplicamos  la función groupBy (que sirve para agrupar los datos de una lista según un criterio establecido), agrupamos según el primer elemento de la lista que sería la hora del dia y obtenemos una lista de listas teniendo un entero con la hora del día  y una tupla con la hora y el texto de los tweets que tiene esa hora y que además tiene los elementos que necesita recibir el método que establecimos arriba  , ahora recorremos esta nueva lista y crearemos una nueva tupla de 3 cuyo primer parámetro es el día en que se publicó el tweet es decir la primera columna , el segundo parámetro llamara a la función “tweet_rtweet_hora”  y enviara a esta como argumentos la lista de listas es decir la segunda columna  y enviara el booleano true para que nos devuelva el número de Re tweets, el tercer parámetro llamara a la función “tweet_rtweet_hora”  y enviara a esta como argumentos la lista de listas es decir la segunda columna  y enviara el booleano false para que nos devuelva el número de tweets.
```
```scala

//escribir segunda consulta
val out = java.io.File.createTempFile("activeHours.csv","csv")
val writer = out.asCsvWriter[(Int,Int,Int)](rfc.withHeader("hour","tweets","retweets"))
tweets_hora.foreach(writer.write(_))
writer.close()
```
![{](https://github.com/functional-programming-utpl-cc/proyectointegrador-valarmorghulis/blob/master/Image2.png)
Tercera consulta:
* Aplicaciones más utilizadas para publicar Tweets
```scala
val devicesn = values.map(x=> x.source.split("<")).flatten //=> aquí creamos la variable devicesn la cual toma el valor al aplicar la función map en values y obtener los datos en el atributo source y sobre el contenido que tienen los valores en este atributo aplicamos la función Split que nos sirve para dividir una cadena según un carácter que en este caso es “<”, después de esto nos quedaría una lista de listas con todos los caracteres por lo que usamos la función flatten para volver a tener una sola cadena. 
val devices2n = devicesn.map(x=>x.split(">").last) //aquí creamos la variable devices2n la cual toma el valor al aplicar la función map en devicesn y volver a aplicar la función Split  con el caracter“>”, y aplicamos la función last que nos devuelve el ultimo elemento de una lista por lo que ya no es necesario aplicar la función flatten dado a que tendríamos una lista con el ultimo elemento que vendría a ser la aplicación que se esta usando 
val devices2 = ListMap(devices2n.groupBy(identity).map( 
  {case(k,v) => (k, v.length)}) //creamos la variable devices2 que ya es el resultado de nuestra consulta y cuyo valor se obtiene al aplicar una listmap sobre la lista devices2n, la función listmap a diferencia de map esta devuelve los elementos en el orden opuesto en el que los inserto, esto nos ayudara al momento de ordenar la tabla, aplicamos la función groupBy en la lista devices2n y ponemos  de argumento “identitty” es decir la función agrupara según los valores dentro de devicesn y las veces que se repiten en forma de una nueva lista, ahora aplicamos la función map  y usamos case(k,v) es decir que en caso de que existan dos elementos en la lista devolverá el primer elemento y la longitud del segundo elemento es otra lista
```
```scala

//escribir tercera consulta
val out = java.io.File.createTempFile("devices.csv","csv")
val writer = out.asCsvWriter[(String,Int)](rfc.withHeader("device","count"))
devices2.foreach(writer.write(_))
writer.close()
```
![l](https://github.com/functional-programming-utpl-cc/proyectointegrador-valarmorghulis/blob/master/Image3.png)
cuarta consulta:
*  Distribucion de hashtags

-Creamos la variable numHashtag cuyo valor se obtiene al  realizar un map sobre values  y llamar la función ujson.read que nos permite leer el texto en formato json que en este caso esta en el atributo entitiesStr , leemos el atributo entitiesStr y aplicamos la función “obj” para navegar en el json y obtener la sección hashtags, usamos la función “.arr” para transformarlo en un array  con todos los hashtags que poseía ese tweet y aplicamos la función length para obtener la cantidad de hashtags que tenia ese tweet ahora aplicamos la función “groupBy(identity)”  y tendremos una lista de listas con el numero de hashtags y todas las veces que esta repetido ahora aplicamos una función map  un case (k,v) y obtenemos el (k,v.length) como en las consultas anteriores 
```scala
val numHashtag = values.map(tweet => ujson.read(tweet.entitiesStr).obj("hashtags").arr.length).groupBy(
      identity).map({case(k,v)=>
      (k,v.length)}) 
```

```scala
//escribir cuarta consulta
val out = java.io.File.createTempFile("numHashtag.csv","csv")
val writer = out.asCsvWriter[(Int,Int)](rfc.withHeader("number_hashtags","count"))
numHashtag.foreach(writer.write(_))
writer.close())
```
![,](https://github.com/functional-programming-utpl-cc/proyectointegrador-valarmorghulis/blob/master/Image4.png)
 
Quinta consulta:
 * Distribucion de menciones

-Creamos la variable distribucion_user_mentions cuyo valor se obtiene al  realizar un map sobre values  y llamar la función ujson.read que nos permite leer el texto en formato json que en este caso está en el atributo entitiesStr , leemos el atributo entitiesStr y aplicamos la función “obj” para navegar en el json y obtener la sección user_mentions, usamos la función “.arr” para transformarlo en un array  con todas las user_mentions que poseía ese tweet y aplicamos la función length para obtener la cantidad de user_mentions que tenia ese tweet ahora aplicamos la función “groupBy(identity)”  y tendremos una lista de listas con el numero de menciones y todas las veces que esta repetido ahora aplicamos una función map  un case (k,v) y obtenemos el (k,v.length) como en las consultas anteriores
```scala 

val distribucion_user_mentions = values.map(tweet => ujson.read(tweet.entitiesStr).obj("user_mentions").arr.length).
  groupBy(identity).map({case(k,v)=>
      (k,v.length)})
```
```scala

//escribir quinta consulta
val out = java.io.File.createTempFile("distribucion_user_mentions.csv","csv")
val writer = out.asCsvWriter[(Int,Int)](rfc.withHeader("number_user_mentions","count"))
distribucion_user_mentions.foreach(writer.write(_))
writer.close()
```
![j](https://github.com/functional-programming-utpl-cc/proyectointegrador-valarmorghulis/blob/master/Image5.png)

Sexta consulta:
 * Distribucion de urls

-Creamos la variable distribucion_urls cuyo valor se obtiene al  realizar un map sobre values  y llamar la función ujson.read que nos permite leer el texto en formato json que en este caso está en el atributo entitiesStr , leemos el atributo entitiesStr y aplicamos la función “obj” para navegar en el json y obtener la sección urls, usamos la función “.arr” para transformarlo en un array  con todas las user_mentions que poseía ese tweet y aplicamos la función length para obtener la cantidad de urls que tenía ese tweet ahora aplicamos la función “groupBy(identity)”  y tendremos una lista de listas con el numero de urls y todas las veces que esta repetido ahora aplicamos una función map  un case (k,v) y obtenemos el (k,v.length) como en las consultas anteriores.
```scala
val distribucion_urls = values.map(tweet => ujson.read(tweet.entitiesStr).obj("urls").arr.length).
  groupBy(identity).map({case(k,v)=> (k,v.length)}) 
```
```scala
//escribir sexta consulta
val out = java.io.File.createTempFile("distribucion_urls.csv","csv")
val writer = out.asCsvWriter[(Int,Int)](rfc.withHeader("numer_urls","count"))
distribucion_urls.foreach(writer.write(_))
writer.close()
```
![h](https://github.com/functional-programming-utpl-cc/proyectointegrador-valarmorghulis/blob/master/Image6.png)

Séptima consulta:
*  Distribución de media

-Creamos la variable media cuyo valor se obtiene al  realizar un map sobre values  y usamos la función try(la función sirve para controlar las excepciones y errores que pueda dar un proceso) que intenta llamar la función ujson.read y leer el atributo entitiesStr y a su ves intenta aplicar la función “obj” para navegar en el json y obtener la sección media,  ahora usamos la función match para controlar los resultados que nos dio el try en caso de  que el try nos devuelva un success devolvemos la cadena “success”  y en caso de que nos devuelva failure devolvemos la cadena “failure”, ahora aplicamos la función “groupBy(identity)”  y tendremos una lista de listas con el numero de urls y todas las veces que esta repetido ahora aplicamos una función map  un case (k,v) y obtenemos el (k,v.length) como en las consultas anteriores.
```scala
val media = values.map(tweet => Try(ujson.read(tweet.entitiesStr).obj("media")) match {case Success(s)=>"success"
case Failure(f)=>"failure"}).groupBy(identity).map({case(k,v) => (k , v.length)}) 
```
 ```scala
//septima consulta
val out = java.io.File.createTempFile("septima.csv","csv")
val writer = out.asCsvWriter[(String,Int)](rfc.withHeader("opcion","count"))
media.foreach(writer.write(_))
writer.close()
```
![d](https://github.com/functional-programming-utpl-cc/proyectointegrador-valarmorghulis/blob/master/Image7.png)

Octava consulta
* Existe una correlación entre el número de amigos y la cantidad de seguidores?
“El Coeficiente de Correlación de Pearson es una medida de la correspondencia o relación lineal entre dos variables cuantitativas aleatorias. En palabras más simples se puede definir como un índice utilizado para medir el grado de relación que tienen dos variables, ambas cuantitativas” (Riquelme, 2019). 
```scala
val distribucion = values.map(tweet => tweet.userFriendsCount.toInt) zip values.map(
  tweet => tweet.userFollowersCount.toInt) //dado que el método que vamos a usar para obtener el coeficiente de Pearson usa una lista con dos enteros usamos la función zip para unir dos listas.  
val x2 = (a:List[(Int,Int)]) => a.map(x=>x._1*1.0) // transformamos a decimal la primera columna 
val y2 = (a:List[(Int,Int)]) => a.map(x=>x._2*1.0) //transformamos a decimal la segunda columna 
val mediav = (a:List[(Int,Int)]) => (x2(a).map(a=> a).sum /a.length).toFloat //obtenemos la media de la primera columna 
val mediav2 = (a:List[(Int,Int)]) => (y2(a).map(a=> a).sum /a.length).toFloat //obtenemos la media de la segunda columna
val x_marginal = (a:List[(Int,Int)])=> Math.sqrt(x2(a).map(x=>Math.pow(x,2)).sum/a.length - Math.pow(mediav(a),2)) //obtenemos la marginal de la primera columna 
val y_marginal = (a:List[(Int,Int)])=> Math.sqrt(a.map(x=>Math.pow(x._2,2)).sum/a.length - Math.pow(mediav2(a),2)) //obtenemos la marginal de la segunda columna
val xpory = (a:List[(Int,Int)]) => (x2(a),y2(a)).zipped.map(_*_) //obtenemos una nueva lista al usar la función zipped con la cual recorremos dos listas  al mismo tiempo y aplicamos un map para multiplicarlas 
val covarianza = (a:List[(Int,Int)]) =>((xpory(a)).sum / a.length) -mediav(a)*mediav2(a) //obtenemos la covarianza
val coef = (a:List[(Int,Int)]) => covarianza(a) / (x_marginal(a)*y_marginal(a)) //obtenemos el coeficiente en la función lambda
val coef2 = coef(distribucion) //=> creamos la variable coef2 que contendrá el valor al llamar la función lambda coef que recibe como argumento la variable distribución 
```
![;](https://github.com/functional-programming-utpl-cc/proyectointegrador-valarmorghulis/blob/master/im5%20(2).png)

Novena consulta:
* El comportamiento de los usuarios. Por cada usuario se debe presentar: la cantidad de seguidores y de amigos, también el número de Tweets y re-tweets
```scala
def processFFCounters2(ffData: List[Tuple3[String,String,String]],isRTweet:Boolean):Int ={
  val countersList = ffData.map(t3 => (t3._2,t3._3))
  if(isRTweet)
    (countersList.flatMap(t2 => List(t2._1)).filter(x=>x.startsWith("RT"))).length
  else
    (countersList.flatMap(t2 => List(t2._2)).filterNot(x=>x.startsWith("RT"))).length
} //función similar a la función tweets y Re tweets en la primera consulta, con pequeños cambios como los argumentos que recibe

def processFFCounters(ffData: List[Tuple3[String,Double,Double]],isFollowers:Boolean):Int ={ //función que recibe  una tupla  de 3, y un valor Boolean 
  val avg = (nums:List[Double])=> nums.sum / nums.length //función lambada para obtener el promedio 
  val countersList = ffData.map(t3 => (t3._2,t3._3)) //obtenemos los seguidores y amigos de la lista
  if(isFollowers) //=> si recibe true  
    avg(countersList.flatMap(t2 => List(t2._1))).toInt //obtiene el promedio al aplicar un flatmap en la variable counterList y obtiene el promedio en la columna 1, finalmente aplica la función toInt para redondear 
  else //si recibe false
    avg(countersList.flatMap(t2 => List(t2._2))).toInt //obtiene el promedio al aplicar un flatmap en la variable counterList y obtiene el promedio en la columna, finalmente aplica la función toInt para redondear
}
def completo(ffData: List[Tuple5[String, Double, Double, String, String]],isTrue:Boolean,tweetOrFriends:Boolean):Int ={ //el método va a recibir una tupla de 5 de tipo de datos (cadena, doble, doble, cadena, cadena) y además dos valores booleanos 
  val datos1 = ffData.map(x=>(x._1,x._2,x._3)) //datos para enviar a la función de seguidores y de amigos
  val datos2 = ffData.map(x=>(x._1,x._4,x._5)) //datos para enviar a la función de tweets y Re tweets
  if(tweetOrFriends:Boolean) //si es true
    processFFCounters(datos1,isTrue) //llama a la función processFFCounters con los argumentos necesarios
  else //si es false
    processFFCounters2(datos2,isTrue) //llama a la función processFFCounters 2 con los  argumentos necesarios
}
val consulta =  values.map(tweet => (tweet.fromUser,tweet.userFollowersCount, tweet.userFriendsCount,tweet.text,tweet.text)).
  groupBy(_._1).map(kv=>(kv._1, completo(kv._2,true,true),completo(kv._2, false,true)
  ,completo(kv._2,true,false),completo(kv._2, false,false))) //realizamos un map en values  y creamos una tupla de 5 con los valores especificados, después la agrupamos por el primer valor obteniendo dos elementos una cadena y una lista de tuplas y realizamos un map y creamos una nueva tupla de 5 donde el primer valor continua sin cambiar, y enviamos la lista de tuplas a la función completo, hasta obtener los parámetros requeridos 

```
```scala
//escribir novena consulta
val out = java.io.File.createTempFile("novena.csv","csv")
val writer = out.asCsvWriter[(String,Int,Int,Int,Int)](rfc.withHeader("usuario","followers","friends","tweet","retweets"))
consulta.foreach(writer.write(_))
writer.close()
```
![;](https://github.com/functional-programming-utpl-cc/proyectointegrador-valarmorghulis/blob/master/Imagen4.png)

Decima consulta:
* Cuantas veces se ah mencionado a un usuario
```scala
def process(a:String, b:Int,lista:List[(String)]):Int ={ //definimos el metodo que recibira una cadena, un entero y una lista de cadenas, ademas devolverá de valor un entero  
  if (lista contains(a)) //usamos la función contains que nos permite buscar si una lista contiene un elemento
    0  else
    b} //en caso de que no se cumpla la condición regresara el mismo valor que obtuvo como argumento

val aux = values.flatMap(tweet => ujson.read(tweet.entitiesStr).obj("user_mentions").arr).map(
  ht=> ht.obj("screen_name").str) // creamos una variable auxiliar que obtiene su valor al mapear la tabla values y usar el ujson y obj para llegar a la sección user_mentions la transformamos a un array y volvemos a usar la función map  para obtener la sección screen_name usamos la función str para transformar el dato a cadena   
val aux2 = ((values.map(x => x.fromUser)).distinct) diff (aux.distinct) //primero obtenemos los nombres de usuario de la tabla  fromUser y usamos la función distinct para no tener duplicados ahora usamos la función diff que nos sirve para seleccionar los usuarios diferentes en la tabla 1 que estén en la tabla 2, la tabla2 vendría a ser la tabla aux anterior 
var aux3 = aux2.union(aux).groupBy(identity).map({case(k,v) => (k,v.length)}) //usamos la función unión para unir ambas listas en una sola lista unidimensional la agrupamos por identidad usamos case y k,v.length  para obtener las veces que se han repetido
var distribucion_mentions = aux3.map(x=> (x._1,process(x._1,x._2,aux2))) //ahora usamos un map en la ultia consulta y creamos una tupla de 2 con la primera columna y enviamos el metodo en la segunda y de argumentos (la primera columna, la segunda y la tabla aux2) , con esto los usuarios que no han sido mencionados aparecerán con 0 en la segunda columna.
```
```scala
//escribir décima consulta
val out = java.io.File.createTempFile("decima.csv","csv")
val writer = out.asCsvWriter[(String,Int)](rfc.withHeader("usuario","mentions"))
distribucion_mentions.foreach(writer.write(_))
writer.close()
```
![.](https://github.com/functional-programming-utpl-cc/proyectointegrador-valarmorghulis/blob/master/Imagen2.png)





