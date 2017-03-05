希赛网 > 问答 > 数据库 > 数据库系统工程 > SQL语言 > 优化SQL话语：in 和not in的替代方案
优化SQL话语：in 和not in的替代方案
提问者： lxm1234567890     发布时间：2014-05-22     浏览：9     回复：0     悬赏：0.0希赛币
优化SQL语句：in 和not in的替代方案
　　用IN写出来的SQL的优点是比较容易写及清晰易懂，这比较适合现代软件开发的风格。
　　但是用IN的SQL性能总是比较低的，从SQL执行的步骤来分析用IN的SQL与不用IN的SQL有以下区别：
　　SQL试图将其转换成多个表的连接，如果转换不成功则先执行IN里面的子查询，再查询外层的表记录，如果转换成功则直接采用多个表的连接方式查询。由此可见用IN的SQL至少多了一个转换的过程。一般的SQL都可以转换成功，但对于含有分组统计等方面的SQL就不能转换了。 推荐在业务密集的SQL当中尽量不采用IN操作符
　　NOT IN 此操作是强列推荐不使用的，因为它不能应用表的索引。推荐用NOT EXISTS 或(外连接+判断为空)方案代替
　　在数据库中有两个表，一个是当前表Info(id,PName,remark,impdate,upstate)，一个是备份数据表bakInfo(id,PName,remark,impdate,upstate)，将当前表数据备份到备份表去，就涉及到not in 和in 操作了：
　　首先，添加10万条测试数据
　　使用not in 和in操作：
　　　　SET STATISTICS TIME ON 
　　GO 
　　--备份数据 
　　insert into bakInfo(id,PName,remark,impdate,upstate) 
　　select id,PName,remark,impdate,upstate from dbo.Info 
　　where id not in(select id from dbo.bakInfo) 
　　GO 
　　SET STATISTICS TIME OFF
　　此操作执行时间：
　　SQL Server 分析和编译时间:
　　CPU 时间 = 0 毫秒，占用时间 = 3 毫秒。
　　SQL Server 执行时间:
　　CPU 时间 = 453 毫秒，占用时间 = 43045 毫秒。
　　(100000 行受影响)
　　SQL Server 分析和编译时间:
　　CPU 时间 = 0 毫秒，占用时间 = 1 毫秒。
　　--更改当前表状态
　　update Info set upstate=1 where id in(select id from dbo.bakInfo)
　　此操作执行时间：
　　SQL Server 分析和编译时间:
　　CPU 时间 = 62 毫秒，占用时间 = 79 毫秒。
　　SQL Server 执行时间:
　　CPU 时间 = 188 毫秒，占用时间 = 318 毫秒。
　　(100000 行受影响)
　　SQL Server 分析和编译时间:
　　CPU 时间 = 0 毫秒，占用时间 = 1 毫秒。
　　--删除当前表数据
　　delete from Info where upstate=1 and id in(select id from dbo.bakInfo)
　　此操作执行时间：
　　SQL Server 分析和编译时间:
　　CPU 时间 = 183 毫秒，占用时间 = 183 毫秒。
　　SQL Server 执行时间:
　　CPU 时间 = 187 毫秒，占用时间 = 1506 毫秒。
　　(100000 行受影响)
　　SQL Server 分析和编译时间:
　　CPU 时间 = 0 毫秒，占用时间 = 1 毫秒。
　　使用join连接替代方案：
　　SET STATISTICS TIME ON 
　　GO 
　　 
　　--备份数据 
　　insert into bakInfo(id,PName,remark,impdate,upstate) 
　　select id,PName,remark,impdate,upstate from 
　　(SELECT Info.id,Info.PName, Info.remark, Info.impdate,Info.upstate, bakInfo.id AS bakID 
　　FROM Info left JOIN 
　　bakInfo ON Info.id = bakInfo.id ) as t 
　　where t.bakID is null and t.upstate=0 
　　GO 
　　SET STATISTICS TIME OFF;
　　此操作执行时间：
　　SQL Server 分析和编译时间:
　　CPU 时间 = 247 毫秒，占用时间 = 247 毫秒。
　　SQL Server 执行时间:
　　CPU 时间 = 406 毫秒，占用时间 = 475 毫秒。
　　(100000 行受影响)
　　SQL Server 分析和编译时间:
　　CPU 时间 = 0 毫秒，占用时间 = 1 毫秒。
　　--更改当前表状态
　　update Info set upstate=1 
　　FROM Info INNER JOIN 
　　 bakInfo ON Info.id = bakInfo.id
　　此操作执行时间：
　　SQL Server 分析和编译时间:
　　CPU 时间 = 4 毫秒，占用时间 = 4 毫秒。
　　SQL Server 执行时间:
　　CPU 时间 = 219 毫秒，占用时间 = 259 毫秒。
　　(100000 行受影响)
　　SQL Server 分析和编译时间:
　　CPU 时间 = 0 毫秒，占用时间 = 1 毫秒。
　　--删除当前表数据
　　delete from Info 
　　FROM Info INNER JOIN 
　　 bakInfo ON Info.id = bakInfo.id 
　　where Info.upstate=1
　　此操作执行时间：
　　SQL Server 分析和编译时间:
　　CPU 时间 = 177 毫秒，占用时间 = 177 毫秒。
　　SQL Server 执行时间:
　　CPU 时间 = 219 毫秒，占用时间 = 550 毫秒。
　　(100000 行受影响)
　　SQL Server 分析和编译时间:
　　CPU 时间 = 0 毫秒，占用时间 = 1 毫秒。
　　可以看出使用join方案比使用not in 和in执行时间要短很多了
　　
sql查询优化(一)，not in及详细讲解提高数据库查询效率
　　$sql="select count(qID) from test_querys where isTested=1　and qID<=$maxID and qID>=$minID and qID not in (select distinct
qID from $left_cr where isSubmit=1 and qID<=$maxID and qID>=$minID)";
　　　　 $sql="SELECT　count(a.qID) from test_querys AS　a left join (select qID from $left_cr where isSubmit=1 and rankVal=1 and qID
<=$maxID and qID>=$minID) AS b on a.qID=b.qID where b.qID is null and a.isTested=1 and a.qID>=$minID and a.qID<=$maxID";
　　1.第一个查询耗时2.9s，第二个查询耗时0.2s！慎用in 操作，用左连接替代之！
　　2.mysql 不支持 差集运算符MINUS
　　附
　　详细讲解提高数据库查询效率的实用方法
　　1.对查询进行优化，应尽量避免全表扫描，首先应考虑在 where 及 order by 涉及的列上建立索引。

　　2.应尽量避免在 where 子句中对字段进行 null 值判断，否则将导致引擎放弃使用索引而进行全表扫描，如：

　　select id from t where num is null

　　可以在num上设置默认值0，确保表中num列没有null值，然后这样查询：

　　select id from t where num=0

　　3.应尽量避免在 where 子句中使用!=或<>操作符，否则将引擎放弃使用索引而进行全表扫描。

　　4.应尽量避免在 where 子句中使用 or 来连接条件，否则将导致引擎放弃使用索引而进行全表扫描，如：

　　select id from t where num=10 or num=20

　　可以这样查询：

　　select id from t where num=10

　　union all

　　select id from t where num=20

　　5.in 和 not in 也要慎用，否则会导致全表扫描，如：

　　select id from t where num in(1,2,3)

　　对于连续的数值，能用 between 就不要用 in 了：

　　select id from t where num between 1 and 3

　　6.下面的查询也将导致全表扫描：

　　select id from t where name like '%abc%'

　　若要提高效率，可以考虑全文检索。

　　7.如果在 where 子句中使用参数，也会导致全表扫描。因为SQL只有在运行时才会解析局部变量，但优化程序不能将访问计划的选择推迟到运行时；它必须在编译时进行选择。然而，如果在编译时建立访问计划，变量的值还是未知的，因而无法作为索引选择的输入项。如下面语句将进行全表扫描：

　　select id from t where num=@num

　　可以改为强制查询使用索引：

　　select id from t with(index(索引名)) where num=@num

　　8.应尽量避免在 where 子句中对字段进行表达式操作，这将导致引擎放弃使用索引而进行全表扫描。如：

　　select id from t where num/2=100

　　应改为:

　　select id from t where num=100*2

　　9.应尽量避免在where子句中对字段进行函数操作，这将导致引擎放弃使用索引而进行全表扫描。如：

　　select id from t where substring(name,1,3)='abc'--name以abc开头的id

　　select id from t where datediff(day,createdate,'2005-11-30')=0--‘2005-11-30’生成的id

　　应改为:

　　select id from t where name like 'abc%'

　　select id from t where createdate>='2005-11-30' and createdate<'2005-12-1'
　　10.不要在 where 子句中的“=”左边进行函数、算术运算或其他表达式运算，否则系统将可能无法正确使用索引。

　　11.在使用索引字段作为条件时，如果该索引是复合索引，那么必须使用到该索引中的第一个字段作为条件时才能保证系统使用该索引，否则该索引将不会被使用，并且应尽可能的让字段顺序与索引顺序相一致。

　　12.不要写一些没有意义的查询，如需要生成一个空表结构：

　　select col1,col2 into #t from t where 1=0

　　这类代码不会返回任何结果集，但是会消耗系统资源的，应改成这样：

　　create table #t(...)

　　13.很多时候用 exists 代替 in 是一个好的选择：

　　select num from a where num in(select num from b)

　　用下面的语句替换：

　　select num from a where exists(select 1 from b where num=a.num)

　　14.并不是所有索引对查询都有效，SQL是根据表中数据来进行查询优化的，当索引列有大量数据重复时，SQL查询可能不会去利用索引，如一表中有字段sex，male、female几乎各一半，那么即使在sex上建了索引也对查询效率起不了作用。

　　15.索引并不是越多越好，索引固然可以提高相应的 select 的效率，但同时也降低了 insert 及 update 的效率，因为 insert 或 update 时有可能会重建索引，所以怎样建索引需要慎重考虑，视具体情况而定。一个表的索引数最好不要超过6个，若太多则应考虑一些不常使用到的列上建的索引是否有必要。

　　16.应尽可能的避免更新 clustered 索引数据列，因为 clustered 索引数据列的顺序就是表记录的物理存储顺序，一旦该列值改变将导致整个表记录的顺序的调整，会耗费相当大的资源。若应用系统需要频繁更新 clustered 索引数据列，那么需要考虑是否应将该索引建为 clustered 索引。

　　17.尽量使用数字型字段，若只含数值信息的字段尽量不要设计为字符型，这会降低查询和连接的性能，并会增加存储开销。这是因为引擎在处理查询和连接时会逐个比较字符串中每一个字符，而对于数字型而言只需要比较一次就够了。

　　18.尽可能的使用 varchar/nvarchar 代替 char/nchar ，因为首先变长字段存储空间小，可以节省存储空间，其次对于查询来说，在一个相对较小的字段内搜索效率显然要高些。

　　19.任何地方都不要使用 select * from t ，用具体的字段列表代替“*”，不要返回用不到的任何字段。

　　20.尽量使用表变量来代替临时表。如果表变量包含大量数据，请注意索引非常有限（只有主键索引）。

　　21.避免频繁创建和删除临时表，以减少系统表资源的消耗。

　　22.临时表并不是不可使用，适当地使用它们可以使某些例程更有效，例如，当需要重复引用大型表或常用表中的某个数据集时。但是，对于一次性事件，最好使用导出表。

　　23.在新建临时表时，如果一次性插入数据量很大，那么可以使用 select into 代替 create table，避免造成大量 log ，以提高速度；如果数据量不大，为了缓和系统表的资源，应先create table，然后insert。

　　24.如果使用到了临时表，在存储过程的最后务必将所有的临时表显式删除，先 truncate table ，然后 drop table ，这样可以避免系统表的较长时间锁定。

　　25.尽量避免使用游标，因为游标的效率较差，如果游标操作的数据超过1万行，那么就应该考虑改写。

　　26.使用基于游标的方法或临时表方法之前，应先寻找基于集的解决方案来解决问题，基于集的方法通常更有效。

　　27.与临时表一样，游标并不是不可使用。对小型数据集使用 FAST_FORWARD 游标通常要优于其他逐行处理方法，尤其是在必须引用几个表才能获得所需的数据时。在结果集中包括“合计”的例程通常要比使用游标执行的速度快。如果开发时间允许，基于游标的方法和基于集的方法都可以尝试一下，看哪一种方法的效果更好。

　　28.在所有的存储过程和触发器的开始处设置 SET NOCOUNT ON ，在结束时设置 SET NOCOUNT OFF 。无需在执行存储过程和触发器的每个语句后向客户端发送 DONE_IN_PROC 消息。

　　29.尽量避免大事务操作，提高系统并发能力。

　　30.尽量避免向客户端返回大数据量，若数据量过大，应该考虑相应需求是否合理。