# PinotDb-Cluster-Setup
Perfect! I can take all of this and create a **well-structured documentation / explanation** of your commands, including what each step does, so you or anyone else can follow it without confusion. Here’s a clean, copy-paste-ready **step-by-step doc** for your **Pinot 1.3.0 + ZooKeeper HA cluster setup on RHEL 9**.

---

# **📘 Pinot 1.3 HA Cluster Setup Documentation – RHEL 9 + Java 21**

| VM  | Components                        | Instance Type | RAM  | Storage   |
| --- | --------------------------------- | ------------- | ---- | --------- |
| VM1 | ZooKeeper-1 + Controller-1        | t3.medium     | 4 GB | 30 GB gp3 |
| VM2 | ZooKeeper-2 + Controller-2        | t3.medium     | 4 GB | 30 GB gp3 |
| VM3 | ZooKeeper-3 + Broker-1 + Server-1 | t3.large      | 8 GB | 50 GB gp3 |
| VM4 | Broker-2 + Server-2               | t3.large      | 8 GB | 50 GB gp3 |

| Port             | Purpose          | Source                     |
| ---------------- | ---------------- | -------------------------- |
| 22               | SSH              | Your IP                    |
| 2181, 2888, 3888 | ZooKeeper        | Security Group (all nodes) |
| 8099             | Controller UI    | Your IP                    |
| 9000             | Broker query API | Your IP                    |
| 8097             | Pinot Server     | Security Group (internal)  |



## **1️⃣ Node Overview**

| Public IP      | Private IP    | Components                        |
| -------------- | ------------- | --------------------------------- |
| 34.247.13.162  | 172.31.2.165  | ZooKeeper-1 + Controller-1        |
| 34.254.151.8   | 172.31.5.81   | ZooKeeper-2 + Controller-2        |
| 54.78.251.184  | 172.31.20.236 | ZooKeeper-3 + Broker-1 + Server-1 |
| 34.244.138.224 | 172.31.24.166 | Broker-2 + Server-2               |

---

## **2️⃣ Prerequisites (All Nodes)**

```bash
sudo dnf update -y
sudo dnf install -y java-21-openjdk java-21-openjdk-devel wget tar git
java -version  # should show Java 21
```

---

## **3️⃣ ZooKeeper Installation (VM1, VM2, VM3)**

```bash
cd /opt
sudo wget https://archive.apache.org/dist/zookeeper/zookeeper-3.9.2/apache-zookeeper-3.9.2-bin.tar.gz
sudo tar -xvzf apache-zookeeper-3.9.2-bin.tar.gz
sudo mv apache-zookeeper-3.9.2-bin zookeeper
sudo mkdir -p /opt/zookeeper/{data,logs}
sudo chown -R ec2-user:ec2-user /opt/zookeeper
```

* Copy config template:

```bash
cp conf/zoo_sample.cfg conf/zoo.cfg
```

* Edit `/opt/zookeeper/conf/zoo.cfg`:

```properties
tickTime=2000
initLimit=10
syncLimit=5
dataDir=/opt/zookeeper/data
dataLogDir=/opt/zookeeper/logs
clientPort=2181
server.1=172.31.2.165:2888:3888
server.2=172.31.5.81:2888:3888
server.3=172.31.20.236:2888:3888
```

* Create `myid` for each ZooKeeper node:

```bash
# VM1
echo "1" > /opt/zookeeper/data/myid
# VM2
echo "2" > /opt/zookeeper/data/myid
# VM3
echo "3" > /opt/zookeeper/data/myid
```

* Start ZooKeeper using `nohup`:

```bash
cd /opt/zookeeper
nohup bin/zkServer.sh start > /opt/zookeeper/logs/zookeeper.out 2>&1 &
bin/zkServer.sh status
tail -f /opt/zookeeper/logs/zookeeper.out
```

---

## **4️⃣ Pinot 1.3.0 Installation (All Nodes)**

```bash
cd /opt
sudo wget https://downloads.apache.org/pinot/apache-pinot-1.3.0/apache-pinot-1.3.0-bin.tar.gz
sudo tar -xvzf apache-pinot-1.3.0-bin.tar.gz
sudo mv apache-pinot-1.3.0-bin pinot
sudo mkdir -p /opt/pinot/{data,logs}
sudo chown -R ec2-user:ec2-user /opt/pinot
export JAVA_OPTS="-Xms512m -Xmx2g"
```

---

## **5️⃣ Start Pinot Components Using nohup**

### **A. Controller (VM1 & VM2)**

```bash
cd /opt/pinot/bin

# VM1
nohup ./pinot-admin.sh StartController \
 -zkAddress 172.31.2.165:2181,172.31.5.81:2181,172.31.20.236:2181 \
 -controllerPort 8099 \
 -clusterName pinot-ha \
 > /opt/pinot/logs/controller1.log 2>&1 &

# VM2
nohup ./pinot-admin.sh StartController \
 -zkAddress 172.31.2.165:2181,172.31.5.81:2181,172.31.20.236:2181 \
 -controllerPort 8099 \
 -clusterName pinot-ha \
 > /opt/pinot/logs/controller2.log 2>&1 &
```

---

### **B. Broker (VM3 & VM4)**

```bash
# VM3
nohup ./pinot-admin.sh StartBroker \
 -zkAddress 172.31.2.165:2181,172.31.5.81:2181,172.31.20.236:2181 \
 -brokerPort 9000 \
 -clusterName pinot-ha \
 > /opt/pinot/logs/broker1.log 2>&1 &

# VM4
nohup ./pinot-admin.sh StartBroker \
 -zkAddress 172.31.2.165:2181,172.31.5.81:2181,172.31.20.236:2181 \
 -brokerPort 9000 \
 -clusterName pinot-ha \
 > /opt/pinot/logs/broker2.log 2>&1 &
```

---

### **C. Server (VM3 & VM4)**

* Create `conf/server.conf` on each Server node:

**VM3:**

```properties
pinot.cluster.name=pinot-ha
pinot.server.port=8097
pinot.server.instance.id=Server_172.31.20.236_8097
pinot.zk.address=172.31.2.165:2181,172.31.5.81:2181,172.31.20.236:2181
```

**VM4:**

```properties
pinot.cluster.name=pinot-ha
pinot.server.port=8097
pinot.server.instance.id=Server_172.31.24.166_8097
pinot.zk.address=172.31.2.165:2181,172.31.5.81:2181,172.31.20.236:2181
```

* Start Pinot Server:

```bash
nohup bin/pinot-admin.sh StartServer \
 -clusterName pinot-ha \
 -zkAddress 172.31.2.165:2181,172.31.5.81:2181,172.31.20.236:2181 \
 > /opt/pinot/logs/server.log 2>&1 &
```

---

## **6️⃣ Verify Cluster**

* **ZooKeeper Status:**

```bash
bin/zkServer.sh status
```

* **Pinot Controller UI:**
  Open in browser: `http://VM1_PUBLIC_IP:8099` (no login if `adminAccessControlEnabled=false`).

* **Query via Broker:**

```bash
curl -X POST \
 -H "Content-Type: application/json" \
 -d '{"sql":"SELECT * FROM mytable LIMIT 5"}' \
 http://VM3_PUBLIC_IP:9000/query/sql
```

* **Logs:**
  `/opt/pinot/logs/` for Pinot
  `/opt/zookeeper/logs/` for ZooKeeper

---


