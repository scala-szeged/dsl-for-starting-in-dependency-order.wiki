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
  13          |resource path: core_dsl/src
  14          |
  15          |project name: sample-dsl-1
  16          | 
  17          |""".stripMargin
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

# Magyarázat

9. és 7. sor: main metódus, a belépési pont és az őt definiáló modul

11 - 17 sor: A DSL szövege, amit parse -olni fogunk

21 - 22 sor: a MyParser.parse metódussal elvégeztetjük a parse -olást és kiiratjuk az eredményt a konzolra

26. sor: a MyParser nevű modul, amely a parser-eket tartalmazza és leszármazik a JavaTokenParsers -ből

28 - 36 sor: a parse metódus amely hasznos módon írja ki az esetleges hibákat

