# 部署指南

## 环境要求
- Java 8 (已过时，应为Java 17)
- Maven 3.2+

## 部署步骤
1. 打包应用: `mvn clean package`
2. 上传JAR文件到服务器
3. 使用命令启动: `java -jar app.jar --server.port=8080`