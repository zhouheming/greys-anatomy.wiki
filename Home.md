Welcome to the greys-anatomy wiki!

greys基于java agent和java rmi实现c/s交互模式
2种监控运行中的java进程
方法1：在目标java进程启动时 加上参数-javaagent:greys.jar port=xxxx,其中targetPort知道rmi绑定的本地端口，然后就可以通过greys.jar知道ip:port远程和目标java进程进行交互了，实际是和agent中启动的rmi service进行交互

方法2：在目标机器上面运行greys.jar 指定本机ip:port，pid等参数，这个时候会先attach agent到目标java进程，attach之后就是让目标java进程加载指定的agent jar包，本例中就是greys.jar，然后就可以和刚加载的agent中rmi service进行交互

方法1和方法2的交互方式一样，不同点就是加载agent的方式不同，方式2就和java进程启动解耦,这个是java 1.6之后才有的特性