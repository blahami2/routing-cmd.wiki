# Input and output
* XML format

## Input
```xml
<root>
  <version>1</version>
  <input_type>SQLITE</input_type>
  <input_properties>path/input.properties</input_properties>
  <reference_output>path/reference_output.xml</reference_output>
  <algorithm>DIJKSTRA</algorithm>
  <priority>TIME</priority>
  <data>
    <input id="1">
      <from latitude="..." longitude="..."/>
      <to latitude="..." longitude="..."/>
    </input>
    <input id="2">
    ...
  </data>
</root>
```

## Output
```xml
<root>
  <version>1</version>
  <algorithm>DIJKSTRA</algorithm>
  <priority>TIME</priority>
  <data>
    <output id="1">
      <time result="155" accuracy="98"/>
      <length result="15515" accuracy="99"/>
    </output>
    <output id="2">
    ...
  </data>
</root>
```

## Reference output
```xml
<root>
  <version>1</version>
  <source>HERE</source>
  <data>
    <output id="1">
      <time result="155"/>
      <length result="15515"/>
    </output>
    <output id="2">
    ...
  </data>
</root>
```