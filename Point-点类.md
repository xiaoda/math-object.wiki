## constructor(input)
构造函数
### Params
* {Object | Array} input
### Return
* {Point}

## getDistanceByPoint(point)
获取点到点的距离
### Params
* {Point | Object | Array} point
### Return
* {Number}

## getPointByVector(vector, distance)
根据矢量获取给定距离的点
### Params
* {Vector | Object | Array} vector
* {Number} Distance
### Return
* {Point}

## getPointByPoint(point, ratio)
根据点获取给定比例的点
### Params
* {Point | Object | Array} point
* {Number} ratio
### Return
* {Point}

## getMiddlePointByPoint(point)
根据点获取中点
### Params
* {Point | Object | Array} point
### Return
* {Point}

## getPointsBesideConnection(point, firstRatio, SecondRatio)
根据点获取连线两侧的点
### Params
* {Point | Object | Array} point
* {Number} firstRatio
* {Number} secondRatio
### Return
* {Array}

## getPointsBesideMiddlePoint(point, ratio)
根据点获取中点两侧的点
### Params
* {Point | Object | Array} point
* {Number} ratio
### Return
* {Array}

## getVectorByPoint(point)
根据点获取矢量
### Params
* {Point | Object | Array} point
### Return
* {Vector}