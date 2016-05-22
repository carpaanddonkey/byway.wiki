1. 项目合并到同一个仓库下
1. master分支：每一个版本的release 上线服务器部署时使用（只由配置管理使用）
1. developer分支：用于每一个功能点的commit。Sprint中每开发一个功能点在developer分支下新建一个function##分支，所有开发人员在function##分支上进行该功能点的开发，完成一个功能点的开发后从function##分支merge到developer分支下。
1. testing 分支：用于测试服务器的自动部署与测试。开发人员从function##分支提交测试到testing分支。
1. Git使用规范：所有commit信息必须以［新增］［更新］［修复］［测试］［部署］等标签开头，后面加上详细解释信息。例如：［新增］注册功能。