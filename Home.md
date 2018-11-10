Welcome to the pegpy wiki!

# Just A MEMORANDUM

## about a dimension of the Weight Matrix
* a weight matrix for convolution has a shape (feature_detector, feature_demention),
where, feature_detector denotes the size of a representation vector and feature_demention denotes the size of one hot vector.
* restriction: feature_detector >> feature_demention

## CanonicalTree Class
### Parameters
* numberOfSiblings (:int) denotes the number of the siblings
* positionInSiblings (:int) denotes the number of the position counted from the left side in the siblings
* tag (:str) denotes a tag name of the tree

### Methods
#### get_children(top: CanonicalTree, depth: int) -> np.array of CanonicalTree
This method gathers all trees in the karnel whose size is defined by `depth`.
##### arguments
* `top` denotes the top node in a kernel
* `depth` defines the depth of the kernel for tree convolution and whose default value is 1