# Input and output
* XML format

## Input
```xml
<root>
  <input_type>SQLITE</input_type>
  <input_properties>path/input.properties</input_properties>
  <reference_output>path/reference_output.xml</reference_output>
  <algorithm>DIJKSTRA</algorithm>
  <priority>TIME</priority>
  <data>
    <input>
      <from latitude="..." longitude="..."/>
      <to latitude="..." longitude="..."/>
    </input>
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
    <output>
      <time result="155" accuracy="98"/>
      <length result="15515" accuracy="99"/>
    </output>
    ...
  </data>
</root>
```

## Reference output
```xml
<root>
  <input_type>SQLITE</input_type>
  <input_properties>path/input.properties</input_properties>
  <reference_output>path/reference_output.xml</reference_output>
  <algorithm>DIJKSTRA</algorithm>
  <priority>TIME</priority>
  <data>
    <input>
      <from latitude="..." longitude="..."/>
      <to latitude="..." longitude="..."/>
    </input>
    ...
  </data>
</root>
```