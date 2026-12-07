# Quarterdeck 官方模板源

Quarterdeck 的官方团队模板源：签名后的模板包加一个静态索引。内容由主仓 `cmd/qdmarket` 从内置模板生成。

## 使用

1. 在控制台「模板市场」注册源地址：
   `https://raw.githubusercontent.com/Efarxs/quarterdeck-templates/main/index.json`
2. 在受信发布者里加入官方公钥，导入时签名状态即为"有效且受信"，无需放行：
   - 公钥（base64）：`9dkQJldOGw+4wBovt2+Cr/XRUHSTZlYpt8wctVS3d80=`
   - key id：`cb1b5f8c403aea9f`

## 重新生成

在 quarterdeck 主仓根目录：`go run ./cmd/qdmarket -key-file <私钥文件> -out <本仓目录>`，然后提交推送。
包版本不可变：模板内容变了必须抬版本号。

## 密钥保管

私钥只存放在维护者的密码库中，不进任何仓库。见主仓 ADR 0041。
