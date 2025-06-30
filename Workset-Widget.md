# Workset Summary

| Visualization type | Description |
|:-----------------|:-----------------|
|Summary         | This visulatization provides a comprehensive summary of the selected workset, detailing its word count, unique word count, longest and shortest documents, highest and lowest vocabulary densities across all the volumes contained within the workset.|

## Components

### Widget component

`/src/components/widgets/Summary/index.tsx`

### LineGraph component to render the summary data

`/src/components/widgets/Summary/lineGraph.tsx`

## How it works

The Workset summary widget receives data from its parent Widget component (/src/components/widgets/index.tsx) through props. The parent component fetches the data and passes it down.

It transforms the graph data to create a combined array for export purposes. This transformation combines document length and density information by using the document ID as a key to match corresponding values from both lengthGraph and densityGraph objects.

```javascript
const chartDataHistogram = useMemo(() => {
    if (data.lengthGraph) {
      var output_array = [];
      for (const [key, value] of Object.entries(data.lengthGraph)) {
        output_array.push({ 'title': value.title, 'length': value.value, 'density': data.densityGraph[key].value })
      }
      return output_array;
    }
    else {
      return [];
    }
  }, [data]);
```

The widget transforms the graph data to create a combined array for export purposes. This transformation merges document length and density information by matching document IDs between the two datasets.

```javascript
const chartDataHistogram = useMemo(() => {
    if (data.lengthGraph) {
      var output_array = [];
      for (const [key, value] of Object.entries(data.lengthGraph)) {
        output_array.push({ 'title': value.title, 'length': value.value, 'density': data.densityGraph[key].value })
      }
      return output_array;
    }
    else {
      return [];
    }
  }, [data]);
```

The widget displays overall workset statistics in a paragraph format. This provides users with a quick overview of the corpus size and vocabulary characteristics.

```javascript
<p>This corpus has { data?.worksetSize } documents with 
    <b>{ data?.totalWords }</b> total words and 
    <b>{ data?.uniqueWords }</b> unique word forms. 
</p>
```

The widget creates a section for document length analysis with a mini line graph. The LineGraph component visualizes the length distribution across documents in the workset.

```javascript
<div style={{ display: 'flex' }}>
            <div style={{ width: '70%' }}>
              <h4>Document Length</h4>  
            </div>
            <div style={{ width: '30%', display: 'flex', justifyContent: 'center', alignItems: 'center' }}>
                <div className="App">
                  <LineGraph data={data?.lengthGraph} />
                </div>
            </div>
          </div>
```

Below the length graph, the widget displays the longest and shortest documents in the workset. These are shown in blue text to highlight them as specific document references.

```javascript
<p>
  Longest: <span style={{ color: 'blue', fontSize: '14px' }}>{data?.longestDoc}; </span><br />
  Shortest: <span style={{ color: 'blue', fontSize: '14px' }}>{data?.shortestDoc}; </span>
</p>
```

Similar to document length, the widget shows vocabulary density with another mini line graph. This represents how varied the vocabulary is across different documents.

```javascript
<div style={{ width: '30%', display: 'flex', justifyContent: 'center', alignItems: 'center' }}>
  <div className="App">
    <LineGraph data={data?.densityGraph} />
  </div>
</div>
```

The widget displays documents with the highest and lowest vocabulary density. This helps identify documents with the most varied or repetitive language use.

```javascript
<p>
  Highest: <span style={{ color: 'blue', fontSize: '14px' }}>{data?.highestDensityDoc}; </span><br />
  Lowest: <span style={{ color: 'blue', fontSize: '14px' }}>{data?.lowestDensityDoc}; </span>
</p>
```

## Full source code

[Here](https://github.com/htrc/torchlite-frontend/blob/develop/src/components/widgets/Summary/index.tsx)