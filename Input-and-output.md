# Input and output
* XML format
## Input
`<root>`
  `<input_type>SQLITE</input_type>`
  `<input_properties>path/input.properties</input_properties>`
  `<reference_output>path/reference_output.xml</reference_output>`
  `<algorithm>DIJKSTRA</algorithm>`
  `<priority>TIME</priority>`
  `<data>`
    `<input>`
      `<from latitude="..." longitude="..."/>`
      `<to latitude="..." longitude="..."/>`
    `</input>`
    `...`
  `</data>`
`</root>`