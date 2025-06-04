# Word Frequency Cloud

| Visualization type | Description |
|:-----------------|:-----------------|
|Word Cloud         | This visualization uses the most frequent words and their frequencies are used to determine the size of each word in the word cloud.|

## Components

### Widget component

`/src/components/widgets/WordCloud/index.tsx`

### WordCloudChart component to render the world cloud data

`/src/components/widgets/WordCloud/WordCloudChart.tsx`

## How it works

The WordCloud widget receives data from its parent Widget component (/src/components/widgets/index.tsx) through props. The parent component fetches the data and passes it down.

The raw data object needs to be converted into an array format that the word cloud visualization library can understand. Each word-frequency pair becomes an object with text and value properties.

```javascript
useEffect(() => {
  // Convert the data object into an array, sort it, and take the top 100
  const newWordCloudData = Object.keys(data).map(entry => ({
    text: entry,
    value: data[entry]
  }));
  setwordCloudData(newWordCloudData);
}, [data]);
```

The transformed word cloud data is synchronized with the global dashboard state using the useDashboardState hook. This allows other dashboard components to access the word cloud data for filtering or analysis purposes.

```javascript
useEffect(() => {
  onChangeWidgetState({
    widgetType: widgetType,
    data: wCloud
  })
}, [widgetType, wCloud])
```

##


It uses `countries-50m.json` under `public` folder to render a Choropleth map.

Map container, using `ref` we handle this DOM and append SVG to this.

```javascript
<div id="graph-container" ref={inputRef} />
```

```javascript
const container = d3.select(inputRef.current);
```

Get `cities` to show markers on the Map.

```javascript
const cities = useMemo(() => {
  const cityMap = mapDataHistogram.reduce((map, item) => {
    if (item.city.trim() === '' || item.cityCoords.trim() === '') {
      return map;
    }
    const coords = item.cityCoords.replace('Point(', '').replace(')', '').split(' ');
    const city = map.get(item.city) || { name: item.city, coordinates: [parseFloat(coords[0]), parseFloat(coords[1])], population: 0 };
    city.population++;
    return map.set(item.city, city);
  }, new Map());
  const cities = Array.from(cityMap.values());
  return cities;
}, [mapDataHistogram]);
```

Draw markers on the map SVG and handle zoom.

```javascript
// Append markers
const markersG = svg
  .append('g')
  // .attr('transform', 'translate(0, 0) scale(0.5)')
  .selectAll('.marker')
  .data(cities)
  .enter()
  .append('circle')
  .attr('class', 'marker')
  .attr('cx', (d) => projection(d.coordinates)[0])
  .attr('cy', (d) => projection(d.coordinates)[1])
  .attr('r', (d) => (8 / maxPopulation) * d.population)
  // .attr('r', (d) => (maxPopulation > 8 ? (8 / maxPopulation) * d.population : d.population * 1.5))
  .each(function (d) {
    d.initialRadius = d3.select(this).attr('r');
  })
  .attr('fill', '#E91E63')
  .attr('stroke', '#FFFFFF')
  .on('mouseover', (event, d) => handleMarkerClick(event, d))
  .on('mouseout', () => {
    const div = d3.select('#tooltip');
    div.style('opacity', 0);
  });

svg.call(zoom);

function zoomed(event) {
  const { transform } = event;
  g.attr('transform', transform);
  g.attr('stroke-width', 1 / transform.k);

  markersG.attr('transform', transform);
  markersG.attr('stroke-width', 1 / transform.k);
  markersG.attr('r', (d) => d.initialRadius / transform.k);
}
```



## Full source code

[Here](https://github.com/htrc/torchlite-frontend/blob/develop/src/components/widgets/WordCloud/index.tsx)