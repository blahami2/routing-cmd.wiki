# Input and output
* XML format

## Input
```xml
<root>
  <version>1</version>
  <runs>1</runs>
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
      <time result="155" unit="s" accuracy="98"/>
      <length result="15515" unit="m" accuracy="99"/>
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
      <time result="155" unit="s"/>
      <length result="15515" unit="m"/>
    </output>
    <output id="2">
    ...
  </data>
</root>
```


## Execution output
```xml
<root>
  <version>1</version>
  <runs>1</runs>
  <algorithm>DIJKSTRA</algorithm>
  <priority>TIME</priority>
  <average>
    <node_searching time="12" unit="ms"/>
    <routing time="101" unit="ms"/>
    <route_building time="1" unit="ms"/>
    <path_loading time="8" unit="ms"/>
  </average>
  <data>
    <output id="1">
      <node_searching time="12" unit="ms"/>
      <routing time="101" unit="ms"/>
      <route_building time="1" unit="ms"/>
      <path_loading time="8" unit="ms"/>
    </output>
    <output id="2">
    ...
  </data>
</root>
```