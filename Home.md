
### window (win7 | win8 | wind10 )用户 注意

1. 安装 vim | gvim | Neovim

     安装 git (如果有就不用下载了)

     需要ctags 制作索引的,下载ctags

     安装 make ,gcc ,g++ 如果你需要开发Clang ，或者使用其相关产品库

2. 下载安装EverVim
     (powershell 管理员身份打开执行)

     `git clone https://github.com/WebGameLinux/EverVim.git  ~\.EverVim   `

     补全 [~\ : 为window用户名录 使用table键 补全为绝对路径最佳,负责可能会出现意外结果]

2.1 安装 [vim-plug](https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim)[其实就是下载plug.vim]
      
      安装方法很简单(Powershell 管理员身份打开)
     `Ps C:\ git clone https://github.com/junegunn/vim-plug.git  ~\.EverVim `
     `Ps C:\ vim ~\vimrc `
      
     (add by WebDwonLoad)

           "Plug-vim 仅仅下载plug.vim 到 ~\.EverVim 文件夹中
            source $evervim_root/plug.vim
       
      
      (add by git clone)   
   
       `    "plug-vim git 克隆下载整个项目时
            source $evervim_root/vim-plug/plug.vim
        `
3. 安装 正式 开始
     (powershell 管理员身份打开)
     (1)查看powershell 可执行权脚本权限
      
      `  Ps: C:\  get-ExecutionPolicy

            RemoteSigned 
      `
   
             注释：科普 powershell 脚本执行权限
             Restricted——默认的设置， 不允许任何script运行
             AllSigned——只能运行经过数字证书签名的script
             RemoteSigned——运行本地的script不需要数字签名，但是运行从网络上下载的script就必须要有数字签名
             Unrestricted——允许所有的script运行
    
   (2)如果查看了powershell 没有可以执行脚本的权限则需要自行设置 , 如果已经有可执行权限则可以跳过这步。
      
       `       PS C:\Windows\system32> Set-ExecutionPolicy RemoteSigned

               执行策略更改
               执行策略可以防止您执行不信任的脚本。更改执行策略可能会使您面临
               about_Execution_Policies 帮助主题中所述的安全风险。是否要更改执行策略?
               [Y] 是(Y)  [N] 否(N)  [S] 挂起(S)  [?] 帮助 (默认值为“Y”): Y  [!!输入Y 回车] 
     ` 
               
         如果报错(红色)：

         ` Set-ExecutionPolicy : 对注册表项
 “HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\PowerShell\1\ShellIds\Microsoft.PowerShell”的访问被拒绝。所在位置 行:1 字符:   20+ set-ExecutionPolicy <<<<  RemoteSigned+ CategoryInfo          : NotSpecified: (:) [Set-ExecutionPolicy], Unautho
 rizedAccessException+ FullyQualifiedErrorId : System.UnauthorizedAccessException,Microsoft.PowerShell.Commands.SetExecutionPolicyCommand `

     说明你不是使用管理员权限打开的powershell 终端！！！
     请在资源管理器中 找到 你的 powershell 
     C:\Windows\System32\WindowsPowerShell\v1.0 [win7]
     然后鼠标右击，以管理员身份运行 powershell.exe
  
  (3) 运行 脚本

     `PS C:\Windows\system32> cd ~\.EverVim`
     `PS C:\Users\chenyu\.EverVim> .\Boot-EverVim.ps1`

       (有红色提示，说gui.vim ,init.vim 不存在 不用担心，脚本会自动处理)
 
  (4) 打开 vim or  gvim or nvim-qt
      
       Esc (命令模式)
       `：PlugInstall`

  (5) 重启vim or gvim or nvim-qt
    