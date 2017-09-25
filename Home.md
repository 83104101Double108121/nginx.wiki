http://www.tuicool.com/articles/mQnAryz

安装nginx:http://www.cnblogs.com/Gukw/archive/2012/05/13/2498328.html
1，http://nginx.org/en/download.html下载http://nginx.org/download/nginx-1.2.0.tar.gz

2,tar -xf nginx-1.2.0.tar.gz

3,进入解压目录  chmod a+rwx *

4,./configure --without-http_rewrite_module

5,make && make install

6,sudo /usr/local/nginx/sbin/nginx

浏览器访问 localhost


sudo ln -s /usr/local/openssl/bin/openssl /usr/bin/openssl  软连接

chown john xx 把文件 xx 的所属者改为john


mac nginx ： sudo /usr/local/nginx/sbin/nginx


Via .babelrc (Recommended)

{
  "plugins": [
    ["transform-runtime", {
      "helpers": false,
      "polyfill": false,
      "regenerator": true,
      "moduleName": "babel-runtime"
    }]
  ]
}


Git update-index --assume-unchanged   /path/file 可以忽略这个修改。从而不用提交到库里面。用于已经追踪的文件

 如果想恢复该文件，可以用
    git update-index --no-assume-unchanged /path/file  来恢复跟踪



git push origin HEAD:refs/heads/feature/[branchName]