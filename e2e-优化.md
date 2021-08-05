
1. https://github.com/FabEdge/fabedge，做下优化，具体可以看看是不是把kubeedge exec给打开，然后client-go的exec来做命令测试。这样就可以不用docker exec了，后面也方便做多节点的
2. 要使用自己添加节点的方式，基于docker exec 来把节点纳管，支持多节点
