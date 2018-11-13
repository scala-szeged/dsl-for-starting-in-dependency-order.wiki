Ez a működőképes kiinduló forráskód. A hozzátartozó magyarázatot lásd a kód után.

```scala
   4  case class StartDslData(resourcePath: ResourcePath, projectName: ProjectName)
   5  ...                         
  20  case class ResourcePath(s: String)
  21  
  22  case class ProjectName(s: String)
  23  ... 
  33  object StartDsl {
  34  
  35    def main(args: Array[String]): Unit = {
  36      ...
  39      val test1 =
  40      """
  41        |resource path: core_dsl/src
  42        |
  43        |project name: sample-dsl-1
  44        | ...
  62        |""".stripMargin
  63  
  64      println(test1)
  65  
  66      val startDslData = MyParser.parse(test1)
  67      startDslData.commandList.foreach(println)
  68      ...
  74      }
  75    }
  76  
  77    
  78    object MyParser extends JavaTokenParsers {
  79  
  80      def parse(s: String): StartDslData = parseAll(MyParser.dsl, s) match {
  81        case Success(startDslData, _) =>
  82          startDslData
  83  
  84        case NoSuccess(msg, next) =>
  85          println(msg)
  86          println(next)
  87          StartDslData(null, null)
  88      }
  89  
  90      def resourcePath = "resource" ~ "path" ~ ":" ~> file ^^ {
  91        f => ResourcePath(f)
  92      }
  93      ...  
 100      def projectName = "project" ~ "name" ~ ":" ~> "[a-z0-9-]+".r ^^ {
 101        pn => ProjectName(pn)
 102      }
 103     
 104      def dsl = resourcePath ~ projectName ^^ {
 105        case resourcePath ~ projectName=> StartDslData(resourcePath, projectName)
 106      }
 107      ...
 142    }
 143  } 
```