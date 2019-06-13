This project utilizes a modified working memory toolkit.

The toolkit can be found here: https://github.com/jlphillipsphd/wmtk

The modified file is https://github.com/jlphillipsphd/wmtk/blob/master/src/AggregateFeatureVector.cpp.

Modification is line 66 changed from:

`static coding_scheme afv_code = WM_CONJ;`

to:

`static coding_scheme afv_code = WM_STATE_CONJ;`

An introduction to the toolkit can be found in the way of the SIR task, found here: https://github.com/zlight97/SIR

These two projects and the initial documentation of the wmtk should be sufficient to handle most questions about this toolkit