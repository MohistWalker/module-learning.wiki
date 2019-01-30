## sql 语句使用汇总：
  * where过滤条件为一个list集合：

```
    select * from pro where id in
    <foreach collections="ids" index="index" item="id" open="(" separator="," close=")">
        #{id}
    </foreach>
```