# folding

see broadcasting

Otherwise folding are just functors:
fold list binary_operator default := fold list++ binary_operator(default,list#1)

// list FROM index, e.g. [1,2,3]>>1 == [2, 3]
// list FROM index, e.g. [1,2,3]++ == [2, 3]
