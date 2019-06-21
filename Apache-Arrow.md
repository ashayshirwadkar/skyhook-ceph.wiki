# Apache Arrow
## Overview
>>Apache Arrow is a cross-language development platform for in-memory data. It specifies a standardized language-independent columnar memory format for flat and hierarchical data, organized for efficient analytic operations on modern hardware.

### Terminologies

**Tables** are collections of columns in accordance to a schema. They are the most capable dataset-providing abstraction in Arrow.

[[images/table.png]]

**Schema**  consists of a sequence of fields, which are metadata describing the columns. A schema by itself does not describe the physical structure of any particular set of data.

**Columns** contains the actual data in the form of *Chunked Arrays*. Chunked Array is a data structure managing a list of primitive Arrow arrays logically as one large array.

[[images/chunked_array.png]]

**Array** is a sequence of values with known length all having the same type.