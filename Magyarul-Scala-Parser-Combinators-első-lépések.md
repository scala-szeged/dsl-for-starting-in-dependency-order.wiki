# Működőképes kiinduló forráskód

 A hozzátartozó magyarázatot lásd a kód után.

```scala
   1  import scala.util.parsing.combinator.JavaTokenParsers
   2  
   3  case class StartDslData(resourcePath: ResourcePath, projectName: ProjectName)
   4  case class ResourcePath(s: String)
   5  case class ProjectName(s: String)
   6  
   7  object StartDsl {
   8    
   9      def main(args: Array[String]): Unit = {
  10          
  11          val test1 =
  12            """
  13             |resource path: core_dsl/src
  14             |
  15             |project name: sample-dsl-1
  16             | 
  17             |""".stripMargin
  18      
  19          println(test1)
  20      
  21          val startDslData = MyParser.parse(test1)
  22          println(startDslData)
  23      }
  24  
  25  
  26    object MyParser extends JavaTokenParsers {
  27  
  28      def parse(s: String): StartDslData = parseAll(MyParser.dsl, s) match {
  29        case Success(startDslData, _) =>
  30          startDslData
  31  
  32        case NoSuccess(msg, next) =>
  33          println(msg)
  34          println(next)
  35          StartDslData(null, null)
  36      }
  37  
  38      def dsl = resourcePath ~ projectName ^^ {
  39        case resourcePath ~ projectName => StartDslData(resourcePath, projectName)
  40      }
  41  
  42      def resourcePath = "resource" ~ "path" ~ ":" ~> file ^^ {
  43        f => ResourcePath(f)
  44      }
  45  
  46      def projectName = "project" ~ "name" ~ ":" ~> "[a-z0-9-]+".r ^^ {
  47        pn => ProjectName(pn)
  48      }
  49  
  50      def file = """[\w\.\-/]+""".r
  51    }
  52  }
```

# A parse-olás szempontjából lényeges kód

9 és 7 sor: main metódus (a belépési pont) és az őt definiáló modul

11 - 17 sor: A DSL szövege, amit parse -olni fogunk. A | jeleket és a tőlük balról

21 - 22 sor: a MyParser.parse metódussal elvégeztetjük a parse -olást és kiiratjuk az eredményt a konzolra

26 sor: a MyParser nevű modul, amely a parser-eket tartalmazza és leszármazik a JavaTokenParsers -ből

28 - 36 sor: a parse metódus amely hasznos módon írja ki az esetleges hibákat

38 - 40 sor: a dsl nevű parser, ami sorrendben hívja a resourcePath és a projectName parsereket. A ^^ előtti rész a felismerést, elfogadást végzi. A ^^ utáni rész pedig új objektumot hoz létre a resourcePath és a projectName parserek által visszaadott objektumokból. A ^^ előtti részben létrejött ~(resourcePath, projectName) összetett objektumot a case ág => előtti része jelen esetben 2 darabra bontja. A => utáni rész használja ezeket a darabokat.

42 sor: A resource path: string literal felismerését végző parser. A resource és a path között akárhány szóközt megengedünk. (Igazából a : előtt is.) A ~> előtti rész csak felismerésre szolgál, de a felismert szöveget a ~> hatására eldobjuk. Csak a ~> utáni részt tartjuk meg, amit jelen esetben a file nevű parser ad vissza.

46 sor: A "[a-z0-9-]+".r formában leírt parser egy reguláris kifejezés segítségével fog parse-olni, ezért végződik .r -re.

50 sor, file nevű parser: A """[\w\.\-/]+""".r reguláris kifejezéssel leírt parser minden szó (word, ezért \w) alkotására alkalmas karaktert elfogad.

# További részletek

3 - 5 sor: Az adatszerkezet definiálása case class-okkal. Az ilyen ostályokból new nélkül is lehet új objektumot legyártani lásd a 35. 39. 43. és 47. sort. 
7 sor: Amikor class helyett object-et írunk nem csak egy osztályt, hanem rögtön az egyet objektum példányt is létrehozzuk. Az ebben az object-ben, modulban definiált metódusok static-ok.

9 sor: A már javában megszokott main matódust látjuk. Az egyetlen argumentuma egy String tömb. Array a típusa és String a tpusparaméter amit [ ] -ek között kell megadni. A visszatérési érték típusa Unit, ami megfelel a javabeli void-nak

11 - 17 sor: A | jeleket és az őket megelőző szóközöket eltávoltítja a stripMargin metódushívás

42 sor: A file nevű parser-nek nincs ^^ -utáni része, így String típusú a visszatérési értéke.

43 sor: mivel a 42. sorban nem összetett típusú eredmény képződött, hanem egy egyszerű String típusú, ezért nem kell case -t használni. Nem fogunk darabokra bontást kifejezni a case és a => között.

46 sor: A "[a-z0-9-]+".r reguláris kifejezés jelentése: A [ ] jelek között karaktereket fogadjuk el, ahol a-z az összes a és z közötti karaktert jelenti magát az a-t és a z-t is beleírtve. A 0-9 kifejezés az összes 0 és 9 közötti karaktert jelenti magát az 0-t és a 9-t is beleírtve. A - karaktert is elfogadjuk, mivel legutolsóként ezt is beírtuk a [ ] közé. A [ ] -ek utáni + jel jelentése, hogy legalább 1 ilyen karaktert elvárunk