
1，备份原网站配置文件
\application\database.php
\application\route.php
\application\extra\maccms.php
\application\extra\bind.php
\application\extra\timming.php
\application\extra\vodplayer.php
\application\extra\voddowner.php

2，检查以下目录搜索 *.php ，删除所有
\static\
\template\
\upload\
\说明文档\

3，删除原有目录及所有文件，并下载最新程序包，覆盖
\addons\
\application\
\extend\
\runtime\
\thinkphp\
\vendor\
\api.php
\index.php
\install.php

4，把刚才备份的配置文件覆盖到application下即可





