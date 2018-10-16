<챗봇>


/dev/vx/dsk/ppfandg/ppfan_data01   60G  370M   56G   1% /DBMS/PPFAN/DATA01
/dev/vx/dsk/ppfandg/ppfan_log      20G  1.5G   18G   8% /DBMS/PPFAN/LOG

[pasppfan@PLCNLPD01 ~]$ free -m
              total        used        free      shared  buff/cache   available
Mem:           7805        1871        1795         704        4138        4710
Swap:          8191           0        8191


[pasppfan@PLCNLPD01 ~]$ du -sh /DBMS/PPFAN/DATA01
284M    /DBMS/PPFAN/DATA01
[pasppfan@PLCNLPD01 ~]$ du -sh /DBMS/PPFAN/LOG/ARCH/
385M    /DBMS/PPFAN/LOG/ARCH/

ppfan     | system | UTF8     | C       | C     |     |                   | 236 MB 

edb=# select count(*) from pg_stat_activity ;
 count
-------
   182
(1 row)


edb=# show max_connections ;
 max_connections
-----------------
 200
(1 row)


----------------------
<ERROR>
거의 모든 에러가 아래 에러임. 존재하지 않는 컬럼에 insert 작업이 수행되고 있음. 
9.4에서 pg_stat_activity의 waiting 컬럼이 없어지고, 9.5에서 wait_event, wait_event_type으로 변경되었는데 이전 버전의 쿼리를 그대로 사용하여 아래 에러 발생.
확인필요.

2018-10-16 13:16:02 KST system/[local]@ppfan 77459 [PG-42703] ERROR:  column psa.waiting does not exist at character 864
2018-10-16 13:16:02 KST system/[local]@ppfan 77459 [PG-42703] QUERY:  insert into epg_stat_activity
        (
        snap_time
        ,datid
        ,datname
        ,pid
        ,usesysid
        ,usename
        ,application_name
        ,client_addr
        ,client_hostname
        ,client_port
        ,run_time
        ,backend_start
        ,xact_start
        ,query_start
        ,state_change
        ,wait_info
        ,waiting
        ,state
        ,backend_xid
        ,backend_xmin
        ,queryid
        ,query
        ,blocking_pid
        ,blocking_user
        )
        select
        sysdate
        ,psa.datid
        ,psa.datname
        ,psa.pid
        ,psa.usesysid
        ,psa.usename
        ,psa.application_name
        ,psa.client_addr
        ,psa.client_hostname
        ,psa.client_port
        ,round((extract(days from (sysdate-psa.query_start))*86400+extract(hour from (sysdate-psa.query_start))*3600+extract(minute from (sysdate-psa.query_start))*60+extract(second from (sysdate-psa.query_start)))::number,0) as run_time
        ,psa.backend_start
        ,psa.xact_start
        ,psa.query_start
        ,psa.state_change
        ,'Wait:'||sw.curr_wait || ',TWC:' || to_char(sw.wait_count) || ',TWT:' || to_char(sw.total_wait_time)
        ,psa.waiting
        ,psa.state
        ,psa.backend_xid
        ,psa.backend_xmin
        ,pss.queryid
        ,psa.query
        ,lck.bpid AS blocking_pid
        ,lck.usename AS blocking_user
        from
        pg_stat_activity psa
        ,(
        select
        swh.backend_id
        ,swh.wait_name curr_wait
        ,sum(sw.wait_count) wait_count
        ,sum(sw.total_wait_time) total_wait_time
        from
        session_waits sw
        ,session_wait_history swh
        where
        swh.seq=1
        and swh.backend_id=sw.backend_id
        group by swh.backend_id, swh.wait_name
        ) sw
        ,pg_stat_statements pss
        ,(
        select
        wl.pid wpid, bl.pid bpid, bpsa.usename
        from
        pg_catalog.pg_locks wl
        ,pg_catalog.pg_locks bl
        ,pg_stat_activity bpsa
        where
        wl.transactionid=bl.transactionid
        and bl.pid = bpsa.pid
        and wl.pid<>bl.pid
        ) lck
        where psa.pid=sw.backend_id(+)
        and psa.query=pss.query(+)
        and psa.state='active'
        and psa.pid = lck.wpid(+)
        and psa.pid <> pg_backend_pid()


<lock>
없음

<temp>
없음

<fatal, shutdown, reload>


<slow log>
하루 약 10건 내외의 슬로우 로그 발생.
2018-10-15 06:03:56 KST eaiuser/10.132.13.62(40231)@ppfan 81057 [PG-00000] LOG:  duration: 11266.253 ms  execute <unnamed>: DECLARE
2018-10-15 07:00:08 KST posbot/10.132.52.58(57580)@ppfan 42386 [PG-00000] LOG:  duration: 7148.770 ms  execute <unnamed>: SELECT fn_shift_userinfo()
2018-10-15 07:00:08 KST posbot/10.132.52.58(57580)@ppfan 42386 [PG-00000] LOG:  duration: 7148.733 ms  plan:
2018-10-15 07:46:04 KST eaiuser/10.132.13.62(40231)@ppfan 81057 [PG-00000] LOG:  duration: 77300.080 ms  execute <unnamed>: DECLARE
2018-10-15 07:46:09 KST eaiuser/10.132.13.62(40231)@ppfan 81057 [PG-00000] LOG:  duration: 5098.627 ms  execute <unnamed>: DECLARE
2018-10-15 07:46:18 KST eaiuser/10.132.13.62(40231)@ppfan 81057 [PG-00000] LOG:  duration: 8121.609 ms  execute <unnamed>: DECLARE
2018-10-15 07:46:35 KST eaiuser/10.132.13.62(40231)@ppfan 81057 [PG-00000] LOG:  duration: 17500.236 ms  execute <unnamed>: DECLARE
2018-10-15 07:53:06 KST eaiuser/10.132.13.62(40231)@ppfan 81057 [PG-00000] LOG:  duration: 390480.227 ms  execute <unnamed>: DECLARE
2018-10-15 07:53:10 KST eaiuser/10.132.13.62(40231)@ppfan 81057 [PG-00000] LOG:  duration: 4189.154 ms  execute <unnamed>: DECLARE


-----

edb=# select datname, age(datfrozenxid) from pg_database ;
  datname  |   age
-----------+---------
 postgres  | 2671150
 edb       | 2671150
 template1 | 2671150
 template0 | 2671150
 ppfan     | 1185421




