# 前言
  heisenberg改编自阿里开源项目cobar, cobar拥有非常好的开源架构，以及对mysql协议和sql语法的支持<br>
  但是对库分表的路由的需求上支持的不是很好，不支持分表，也不支持读写分离等，<br>
  所以在基础上做了大量改造<br>
  使其更加适合用于更灵活的分库分表，减少db连接数的消耗<br>

# 架构文档
下面是当时在组内宣读的一个ppt，写的较为简单
[heisenberg架构ppt](https://github.com/brucexx/myImgRepo/blob/master/%E5%88%86%E5%BA%93%E5%88%86%E8%A1%A8%E4%B8%AD%E9%97%B4%E4%BB%B6heisenberg.pptx)