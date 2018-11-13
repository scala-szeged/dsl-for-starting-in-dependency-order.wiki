```scala
object StartDsl {

  def main(args: Array[String]): Unit = {

    val test1 =
    """
      |resource path: core_dsl/src
      |
      |project name: sample-dsl-1
      |
      |""".stripMargin

    println(test1)

    val startDslData = MyParser.parse(test1)
    startDslData.commandList.foreach(println)
```