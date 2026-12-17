# henry-rag-ai-parent

`henry-rag-ai` 父工程（packaging=pom），统一管理 `henry-rag-ai-back` 等子模块的依赖版本。

- 坐标：`com.xs:henry-rag-ai:xs-1.0`
- 统一管理：Spring Boot 3.4.2、Spring AI 1.0.0、Spring AI Alibaba 1.0.0.2 及 Hutool、OSS、MyBatis-Plus、Fastjson2、JJWT、PageHelper、IK Analyzer、Druid、MySQL 驱动等
- 公共依赖：`javax.xml.bind:jaxb-api`（JJWT 0.9.x 在 JDK 17 下解析 JWT 所需）

## 安装到本地仓库

```bash
mvn -N install
```

父 POM 安装后，子模块 `henry-rag-ai-back` 可直接继承使用。
