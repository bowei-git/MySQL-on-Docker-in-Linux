# Linux 上使用 Docker 執行 MySQL 實驗

這個專案示範如何在 **Linux 環境** 中，使用 **Docker 容器** 執行 **MySQL**，並建立一個簡單的資料庫與資料表來進行測試。

---

## 前置需求
- Ubuntu / Debian 系列的 Linux  
- 具有 `sudo` 權限  
- 可連上網路  

---

## 安裝步驟

1. **更新系統並安裝必要套件**
   ```bash
   sudo apt-get update
   sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
   ```

2. **加入 Docker 軟體來源**
   ```bash
   sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
   sudo apt-get update
   ```

3. **安裝 Docker**
   ```bash
   sudo apt-get install docker-ce
   sudo apt install docker.io
   ```

4. **啟動並設為開機自動執行**
   ```bash
   sudo systemctl start docker
   sudo systemctl enable docker
   ```

5. **確認 Docker 版本**
   ```bash
   sudo docker --version
   ```

---

## 在 Docker 中執行 MySQL

1. **下載 MySQL 映像檔**
   ```bash
   sudo docker pull mysql:latest
   ```

2. **建立持久化資料卷**
   ```bash
   sudo docker volume create mysql_data
   sudo docker volume ls
   ```

3. **執行 MySQL 容器**
   ```bash
   sudo docker run --name mysql-server -d \
   -e MYSQL_ROOT_PASSWORD=temp123 \
   -p 3306:3306 \
   -v mysql_data:/var/lib/mysql \
   mysql:latest
   ```

4. **查看正在執行的容器**
   ```bash
   sudo docker ps
   ```

---

## 使用 MySQL

1. **進入 MySQL Shell**
   ```bash
   sudo docker exec -it mysql-server mysql -u root -p
   ```

2. **在 MySQL 內建立資料庫與資料表**
   ```sql
   CREATE DATABASE test_db;
   USE test_db;

   CREATE TABLE users (
       id INT AUTO_INCREMENT PRIMARY KEY,
       name VARCHAR(50) NOT NULL,
       email VARCHAR(100) UNIQUE
   );

   INSERT INTO users (name, email) VALUES ('Alice', 'alice@example.com');
   INSERT INTO users (name, email) VALUES ('Bob', 'bob@example.com');

   SELECT * FROM users;
   EXIT;
   ```

---

## 管理容器

- **停止 MySQL 容器**
  ```bash
  sudo docker stop mysql-server
  ```

- **查看容器**
  ```bash
  sudo docker ps
  sudo docker ps -a
  ```

- **重新啟動容器**
  ```bash
  sudo docker start mysql-server
  ```

- **再次連線並查詢資料**
  ```bash
  sudo docker exec -it mysql-server mysql -u root -p
  USE test_db;
  SELECT * FROM users;
  ```

---

## 注意事項
- 預設 root 密碼為：`temp123`  
- 資料會持久化存放在 Docker volume `mysql_data`  
- 若本機已有 MySQL 佔用 `3306` 連接埠，請修改對應的 `-p` 參數  
