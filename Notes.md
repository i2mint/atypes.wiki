# terminology mindmap

![image](https://user-images.githubusercontent.com/1906276/134739932-6476eb4f-0755-4493-9c3b-597e6f461d09.png)

## Vocabulary

### Nouns
- **Source**: Specification of source input (not input itself)
- **Reader**: Example, a generator of source data
- **Generator**: Iterable component
- **Buffer**: Temporarily saves a limited amount of data
- **Segment**: data that occurred during a given time interval
- **Segmenter**: Provides a generator of "segments"
- **Chunker**: Segmenter outputing fix-length segments
- **Filter**: Output less than input
- **Merger**: Aggregates multiple inputs
- **Featurizer**: Computes features of input
- **Learner**: A component that has learnable params
- **Model**: (fitted learner)


### Adjectives
- **Iterable**: You can iterate over, consume (e.g. arrays, streams, DB cursors, etc.)
- **Sliceable**: Sequence where you can get data given interval
- **Learnable**: Has parameters that can be "trained" by data
- **Horizontal/Vertical**: To denote dimensions of data. Horizontal would be the time (or other order) axis, vertical the "field" dimension

### Verbs
- **Feed**: Input, source, define input declaratively
- **Select**: Filter, extract, restructure, prepare, ...
- **Do**: Retrieve, transform, store, compute, ...

