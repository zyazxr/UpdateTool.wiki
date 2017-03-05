http://www.cnblogs.com/dajiang02/archive/2011/08/13/2136929.html

16、说明：包括所有在 TableA 中但不在 TableB和TableC 中的行并消除所有重复行而派生出一个结果表
(select a from tableA ) except (select a from tableB) except (select a from tableC)

10：获取某一个表的所有字段
select name from syscolumns where id=ob<x>ject_id('表名')
select name from syscolumns where id in (select id from sysob<x>jects where type = 'u' and name = '表名')