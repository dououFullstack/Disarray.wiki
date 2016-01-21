### Mongo常用操作语句
- query
  - $sum 求和
  - $avg 平均
  - $ne 不等于
  - $lt 小于
  - db.users.find().skip(10).limit(2) 跳过前10条返回2条  返回第11,12条
  - db.susers.find( {$where: function() {return this.port == 8080' } }, {port: 1} )
- update
  - db.users.update({_id: ""}, {$set: {port: 3128} } ) 把id为""的字段的port更新为3128
  - db.users.update({_id: ""}, {$set: { newFiled: "new"} } ) :可以update之前不存在的数据 :+1: scameFree的体现
  - db.users.update({_id: ""}, {$unset: { newFiled: 1} } ) $unset删除newFiled这个字段
  - db.users.update({_id: ""}, {$set: { newFiled: [] } } ) 增加了一个空数组
  - db.users.update({_id: ""}, {$push: { newFiled: 1 } } ) 往newFiled数组里面追加数据1
  - db.users.update({_id: ""}, {$addRoSet: { newFiled: 1 } } )往数组追加数据但之前如果存在相同数据则不会追加

### MongoDB Aggregation(聚合)
 * 实质就是降维变换(具有大量数据的集合降维为少量数据的结果集)
  - $match
  - $group
 * 举例
  - db.users.aggregate( [ {$match: {validation: {$ne:null}}}]) validation不为空的结果集
  - db.users.aggregate( [ {$match: {validation: {$ne:null}}}, {$project: {host: 1, port:1}}]) validation不为空的结果集只显示host和port字段 ($project投影)
  - db.users.aggregate( [ {$match: {validation: {$ne:null}}}, {$project: {host: 1, port:1}}, {$group: {_id: "$port", count: {$sum: 1}}}])  把上面返回的结果集里面的port字段作为新结果集的主键id,count最为统计出现次数的字段 $project可以不要(起到的作用只是决定结果集显示的数据字段的限制)

### MongoDB Perlica Set(复制集)
 * 

### MongoDB Map Reduce
 * Map 映射,
 * Reduce 
 * db.name.mapReduce( mapfunction() { emit( , , )}, reducefunction() {}, {query: {}, out: "haha"} )

### MongoDB Index
 * db.name.getIndexSpecs() 查看name集合的Index
 * db.name.createIndex({"key name": 1}) 建立普通的索引
 * db.name.createIndex({"key name": 1, "key name": 1}) 
 * db.name.dropIndex({"Indexname}) 删除索引 
 * db.name.createIndex({"key name": 1, "key name": 1}, {unique: true}) 建立唯一性索引
 * db.name.createIndex({"key name": 1, "key name": 1}, {expireAfterSeconds: 3600})  建立TTL索引  3600s后自动清除
 * db.name.createIndex({ user_name: "doudou", "tel": "13412133311", "email": "a@b.com"}, {unique: true, partialFilterExpression:{tel: {$ne: null}}}) 
 * 地理空间索引