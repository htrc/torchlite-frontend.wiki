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

The actual word cloud visualization is handled by the WordCloudChart component. The main widget creates a container with fixed height and passes the transformed data to this component.

```javascript
<Box sx={{ height: '400px', position: 'relative' }} ref={chartWrapper}>
  <WordCloudChart data={wCloud}></WordCloudChart>
</Box>
```

## Full source code

[Here](https://github.com/htrc/torchlite-frontend/blob/develop/src/components/widgets/WordCloud/index.tsx)