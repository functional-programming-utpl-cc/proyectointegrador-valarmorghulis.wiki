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
- import java.io.File // Esta librería nos sirve para la lectura y escritura de los archivos csv.
- import java.time.LocalDateTime // Esta librería nos sirve para facilitar el trabajo de las fechas en los archivos csv.
- import java.time.format.DateTimeFormatter // Esta es una librería complementaria a la anterior.
- import scala.collection.immutable.ListMap // Esta nos provee  la herramienta “listMap” para el filtrado de los datos //Ahora procedemos a escribir el código para leer el archivo csv entregado y transformarlo a una lista, como es lo //siguiente
- import scala.math.Ordering
- import kantan.csv._
- import kantan.csv.ops._
- import kantan.csv.generic._
- import kantan.csv.java8.localDateTimeDecoder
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
implicit val decoder: CellDecoder[LocalDateTime] = localDateTimeDecoder(formatDateTime)
val dataSource = new File(path2DataFile).readCsv[List, Tweet](rfc.withHeader)
val values = dataSource.collect({case Right(tweet) => tweet})
```

La primera consulta que se nos pide es:

* Número de Tweets y ReTweets por día. => para realizar esta consulta primero debemos diferenciar entre tweets y retweets, en la data entregada esta diferencia se aprecia que en la columna Text, un tweet normal empieza directamente por el contenido del tweet en sí, y cuando un tweet es un ReTweet empieza con RT antes del texto, por lo que debemos de pasar esta condición a la consulta, quedando el código de la siguiente manera: 

```scala
val filterTable = values.filter(x=> x.text.startsWith("RT"))
val filterTable2 = values.filterNot(x=> x.text.startsWith("RT"))
def tweet_rtweet_dia(ffData: List[Tuple3[Int,String,String]],isRTweet:Boolean):Int ={

  val countersList = ffData.map(t3 => (t3._2,t3._3))
  if(isRTweet)
    (countersList.flatMap(t2 => List(t2._1)).filter(x=>x.startsWith("RT"))).length
  else
    (countersList.flatMap(t2 => List(t2._2)).filterNot(x=>x.startsWith("RT"))).length
}
val tweets_dia = values.map(tweet => (tweet.time.getDayOfMonth,tweet.text,tweet.text)).
  groupBy(_._1).map(kv=>(kv._1, tweet_rtweet_dia(kv._2,true),tweet_rtweet_dia(kv._2, false)))
```

```scala
//escribir primera conslta
val out = java.io.File.createTempFile("activeDays.csv","csv")
val writer = out.asCsvWriter[(Int,Int,Int)](rfc.withHeader("day","tweets","retweets"))
tweets_dia.foreach(writer.write(_))
writer.close()

```


Segunda consulta:
* Número de Tweets y ReTweets por hora
```scala
def tweet_rtweet_hora(ffData: List[Tuple3[Int,String,String]],isRTweet:Boolean):Int ={

  val countersList = ffData.map(t3 => (t3._2,t3._3))
  if(isRTweet)
    (countersList.flatMap(t2 => List(t2._1)).filter(x=>x.startsWith("RT"))).length
  else
    (countersList.flatMap(t2 => List(t2._2)).filterNot(x=>x.startsWith("RT"))).length
}
val tweets_hora = values.map(tweet => (tweet.time.getHour,tweet.text,tweet.text)).
  groupBy(_._1).map(kv=>(kv._1, tweet_rtweet_dia(kv._2,true),tweet_rtweet_dia(kv._2, false)))
```
```scala

//escribir segunda consulta
val out = java.io.File.createTempFile("activeHours.csv","csv")
val writer = out.asCsvWriter[(Int,Int,Int)](rfc.withHeader("hour","tweets","retweets"))
tweets_hora.foreach(writer.write(_))
writer.close()
```
Tercera consulta:
* Aplicaciones más utilizadas para publicar Tweets
```scala
val devicesn = values.map(x=> x.source.split("<")).flatten
val devices2n = devicesn.map(x=>x.split(">").last)
val devices2 = ListMap(devices2n.groupBy(identity).map(
  {case(k,v) => (k, v.length)}).toSeq.sortWith(
  _._2 > _._2):_*)

val devices = ListMap(values.map(tweet => tweet.source.split(" ").last).groupBy(identity).map(
  {case(k,v) => (k, v.length)}).toSeq.sortWith(
  _._2 > _._2):_*)
```
```scala

//escribir tercera consulta
val out = java.io.File.createTempFile("devices.csv","csv")
val writer = out.asCsvWriter[(String,Int)](rfc.withHeader("device","count"))
devices2.foreach(writer.write(_))
writer.close()
```
cuarta consulta:
*  Distribucion de hashtags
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
 Quinta consulta:
 * Distribucion de menciones
```scala 
val numHashtag = values.map(tweet => ujson.read(tweet.entitiesStr).obj("hashtags").arr.length).groupBy(
      identity).map({case(k,v)=>
      (k,v.length)})
```
```scala

//escribir quinta consulta
val out = java.io.File.createTempFile("distribucion_user_mentions.csv","csv")
val writer = out.asCsvWriter[(Int,Int)](rfc.withHeader("number_user_mentions","count"))
distribucion_user_mentions.foreach(writer.write(_))
writer.close()
```
Sexta consulta:
 * Distribucion de urls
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
Septima consulta:
*  Distribución de media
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
Octava consulta
* Existe una correlación entre el número de amigos y la cantidad de seguidores?
```scala
val distribucion = values.map(tweet => tweet.userFriendsCount.toInt) zip values.map(
  tweet => tweet.userFollowersCount.toInt)
val x2 = (a:List[(Int,Int)]) => a.map(x=>x._1*1.0)
val y2 = (a:List[(Int,Int)]) => a.map(x=>x._2*1.0)
val mediav = (a:List[(Int,Int)]) => (x2(a).map(a=> a).sum /a.length).toFloat
val mediav2 = (a:List[(Int,Int)]) => (y2(a).map(a=> a).sum /a.length).toFloat
val x_marginal = (a:List[(Int,Int)])=> Math.sqrt(x2(a).map(x=>Math.pow(x,2)).sum/a.length - Math.pow(mediav(a),2) )
val y_marginal = (a:List[(Int,Int)])=> Math.sqrt(a.map(x=>Math.pow(x._2,2)).sum/a.length - Math.pow(mediav2(a),2))
val xpory = (a:List[(Int,Int)]) => (x2(a),y2(a)).zipped.map(_*_)
val covarianza = (a:List[(Int,Int)]) =>((xpory(a)).sum / a.length) -mediav(a)*mediav2(a)
val coef = (a:List[(Int,Int)]) => covarianza(a) / (x_marginal(a)*y_marginal(a))
val coef2 = coef(distribucion)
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
}

def processFFCounters(ffData: List[Tuple3[String,Double,Double]],isFollowers:Boolean):Int ={
  val avg = (nums:List[Double])=> nums.sum / nums.length
  val countersList = ffData.map(t3 => (t3._2,t3._3))
  if(isFollowers)
    avg(countersList.flatMap(t2 => List(t2._1))).toInt
  else
    avg(countersList.flatMap(t2 => List(t2._2))).toInt
}
def completo(ffData: List[Tuple5[String, Double, Double, String, String]],isTrue:Boolean,tweetOrFriends:Boolean):Int ={
  val datos1 = ffData.map(x=>(x._1,x._2,x._3))
  val datos2 = ffData.map(x=>(x._1,x._4,x._5))
  if(tweetOrFriends:Boolean)
    processFFCounters(datos1,isTrue)
  else
    processFFCounters2(datos2,isTrue)
}
val consulta =  values.map(tweet => (tweet.fromUser,tweet.userFollowersCount, tweet.userFriendsCount,tweet.text,tweet.text)).
  groupBy(_._1).map(kv=>(kv._1, completo(kv._2,true,true),completo(kv._2, false,true)
  ,completo(kv._2,true,false),completo(kv._2, false,false)))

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
def process(a:String, b:Int,lista:List[(String)]):Int ={
  if (lista contains(a))
    0  else
    b}

val aux = values.flatMap(tweet => ujson.read(tweet.entitiesStr).obj("user_mentions").arr).map(
  ht=> ht.obj("screen_name").str)
val aux2 = ((values.map(x => x.fromUser)).distinct) diff (aux.distinct)
var aux3 = aux2.union(aux).groupBy(identity).map({case(k,v) => (k,v.length)})
var distribucion_mentions = aux3.map(x=> (x._1,process(x._1,x._2,aux2)))
```
```scala
//escribir décima consulta
val out = java.io.File.createTempFile("decima.csv","csv")
val writer = out.asCsvWriter[(String,Int)](rfc.withHeader("usuario","mentions"))
distribucion_mentions.foreach(writer.write(_))
writer.close()
```
![.](https://github.com/functional-programming-utpl-cc/proyectointegrador-valarmorghulis/blob/master/Imagen2.png)





