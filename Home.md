Antes de empezar crearemos el proyecto con maven:
mvn archetype:generate -DarchetypeGroupId=org.apache.maven.archetypes -DarchetypeArtifactId=maven-archetype-quickstart
Posteriormente tendremos que poner el comando mvn eclipse: eclipse  para poder abrir el proyecto con eclipse.
Una vez en eclipse en el pom.xml tendremos que añadirle la dependencia de testNg
      <dependency>
  		<groupId>org.testng</groupId>
  		<artifactId>testng</artifactId>
 		<version>7.8.0</version>
  		<scope>test</scope>
	</dependency>
Crearemos una clase TestNG que se llamará IntegerTest y tendrá unas pruebas que darán los siguientes resultados:

testSuma que deberá  dar como resultado 12
testResta que deberá dar como resultado 7
testMultiplicacion que deberá dar como resultado 24
testDivision que deberá dar como resultado 5

