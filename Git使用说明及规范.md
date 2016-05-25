# Git使用说明及规范

* ###  所有项目合并到同一个仓库下

* ###  master分支：

     每一个版本的release 上线服务器部署时使用（只由配置管理使用），每次release使用tags打上标签并标注说明。

* ###  developer分支：

     用于每一个功能点的commit。Sprint中每开发一个功能点在developer分支下新建三个分支（feature_##、bug_##、refactor_##，开发人员创建），所有开发人员feature_##分支上进行该功能点的开发，完成开发后从feature_##分支merge到developer分支下；如有bug则merge到bug_##分支上进行bug修复，如需重构则merge到refactor_##分支上进行重构，完成后merge回feature_##分支。

* ###  testing 分支：

     用于测试服务器的自动部署与测试。开发人员从feature_##分支提交测试到testing分支。

* ###  Git使用规范：

     所有commit信息必须以［新增］［更新］［修复］［测试］［部署］等标签开头，后面加上项目名与详细解释信息。例如：［新增］serverapi注册功能接口。

* ###  参考: 
     
     http://www.liaoxuefeng.com/wiki/0013739516305929606dd18361248578c67b8067c8c017b000