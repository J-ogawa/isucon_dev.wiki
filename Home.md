# env

```
ISUBATA_DB_HOST=db
ISUBATA_DB_USER=isucon
ISUBATA_DB_PASSWORD=isucon
```

|Name|Local IP|Global IP||
|---|---|---|---|
|app3511|192.168.101.1|59.106.217.62|
|app3512|192.168.101.2|163.43.29.251|
|app3513|192.168.101.3|59.106.213.87|**db**|

http://59.106.217.62/

http://163.43.29.251/

**3番目がmysql**

## pass
**JWOyAfMYZsA23sSmcaH4opyr**
```
ssh isucon@59.106.217.62
ssh isucon@163.43.29.251
ssh isucon@59.106.213.87
```

## systemd
… 😓 

### 定義
`/etc/systemd/system/isubata.ruby.service`
### 稼働一覧
`sudo systemctl list-units --type=service | grep isubata`
### 再起動
`sudo systemctl restart isubata.ruby.service`

```
# enableが自動起動
$ sudo systemctl stop    isubata.python.service
$ sudo systemctl disable isubata.python.service
$ sudo systemctl start  isubata.ruby.service
$ sudo systemctl enable isubata.ruby.service
```
### services
```
nginx.service
mysql.service
```

## spec

```
isucon@app3511:~$ free -m
              total        used        free      shared  buff/cache   available
Mem:            992         159         229           6         602         664
Swap:          4095           0        4095

isucon@app3511:~$ cat /proc/cpuinfo
processor	: 0
vendor_id	: GenuineIntel
cpu family	: 6
model		: 63
model name	: Intel(R) Xeon(R) CPU E5-2650 v3 @ 2.30GHz
stepping	: 2
microcode	: 0x1
cpu MHz		: 2294.702
cache size	: 4096 KB
physical id	: 0
siblings	: 1
core id		: 0
cpu cores	: 1
apicid		: 0
initial apicid	: 0
fpu		: yes
fpu_exception	: yes
cpuid level	: 13
wp		: yes
flags		: fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush mmx fxsr sse sse2 ss syscall nx pdpe1gb lm constant_tsc arch_perfmon nopl eagerfpu pni pclmulqdq ssse3 fma cx16 pcid sse4_1 sse4_2 x2apic movbe popcnt tsc_deadline_timer aes xsave avx f16c rdrand hypervisor lahf_lm abm fsgsbase bmi1 avx2 smep bmi2 invpcid xsaveopt
bugs		:
bogomips	: 4589.40
clflush size	: 64
cache_alignment	: 64
address sizes	: 46 bits physical, 48 bits virtual
power management:
```

