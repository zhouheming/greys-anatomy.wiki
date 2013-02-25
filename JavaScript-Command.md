- 本节为您介绍javascript命令的基本使用方法.
 - 样例代码
```
public class GreysCase {

	private int count;

	public void executePlus(CalculateData data) {
		count += data.getCount();
	}

	public void executeSub(CalculateData data) {
		count -= data.getCount();
	}

	public void setCount(int count) {
		this.count = count;
	}

	public int getCount() {
		return count;
	}
	
	/**
	 * 计算数据携带类
	 *
	 */
	public static class CalculateData{
		private int count;

		private CalculateData(int count) {
			this.count = count;
		}

		public int getCount() {
			return count;
		}

		public void setCount(int count) {
			this.count = count;
		}
		
	}
	
	public static void main(String... args) throws InterruptedException{
		GreysCase greysCase = new GreysCase();
		
		Random r = new Random();
		while(true){
			int rCount = r.nextInt(10);
			//随机执行plus和sub 方法
			if(r.nextInt(2) == 0){
				greysCase.executeSub(new CalculateData(rCount));
			}else{
				greysCase.executePlus(new CalculateData(rCount));
			}
			//每次计算完后随机休息一会，喝杯茶
			Thread.sleep(r.nextInt(1000));
		}
	}
}
```
    (如果你已看过其他命令的介绍并且了解了我们样例代码的内容，那么这个样例代码不用细看了，他们一同一个^_^)简单的阅读这个样例代码之后，逻辑很简单，即无限循环随机对count值进行加减。依靠这个样例代码我们就可以开始学习greys使用了。


 - javascript命令

    1.通过watch命令我们可以简单的观测方法执行过程中的一些相关信息，javascript也可以做同样的事情，并且更加强大。他可以通过javascript脚本来完成我们更复杂的观测需求。

    我们现在需要观察execute方法时，加了哪些数，减了哪些数。首先需要准备javascript脚本。
```
function before(p,o,m,t){
	o.println(p.target.targetBehavior.name+': '+p.parameters[0].count+'\n');
}
```
这个脚本是打印出侦测到的方法的方法名，并在方法执行前，将第一个参数的count字段打印出来。当我们观测execute开头的方法时，就可以看到每次加和减时的随机数
```
ga?>javascript -class .*GreysCase.* -method .*execute.* -file /home/jiangyi/greys.js 
---------------------------------------------------------------
done. probe:c-Cnt=2,m-Cnt=2
executePlus: 0
executeSub: 4
executeSub: 7
executePlus: 6
executePlus: 2
```
通过javascript命令将executeplus和sub方法名及参数都打印了出来，这样我们就能实时看到每次随机加减的数到底是多少了

    2.javascript还带有一个特殊的全局Map，他可以帮你记录每次方法调用过程中你的脚本中需要共享的参数。
    例如，我们可以统计，10次executePlus方法执行后，总共加了几。这需要把每次的参数累加起来。
    ok，先看看js脚本
```
function create(o,m,t){
	m.put('plusCount',0);
	m.put('count',0);
}
function finished(p,o,m,t){    
        o.println('input count='+p.parameters[0].count+'\n');
        var count = parseInt(m.get('plusCount')) + parseInt(p.parameters[0].count);
	m.put('plusCount',count);
        if(m.get('count') > 9){
		o.println('this 10th plus count = '+m.get("plusCount")+'\n');
	        m.put('count',0);
                m.put('plusCount',0);
        }else{
                m.put('count',parseInt(m.get('count'))+parseInt(1));
        }
}
```
这个脚本实现了javascript命令的两个接口，create和finished。 
create则是任务创建时执行的。我们看到，这里先将m这个map里放入两个初始值，一个是累加的数，另一个是方法执行次数。 
finished方法在方法执行结束后执行，里面对plusCount进行了累加。
```
ga?>javascript -class .*GreysCase.* -method .*executePlus.* -file /home/jiangyi/greys.js
---------------------------------------------------------------
done. probe:c-Cnt=2,m-Cnt=1
input count=6
input count=0
input count=4
input count=7
input count=5
input count=5
input count=7
input count=3
input count=6
input count=3
input count=6
this 10th plus count = 52.0
```
通过javascript命令执行了我们的js脚本之后，可以看到数次调用之后，打印了每次的参数，并且算出了总的加数。
利用这个全局map，你是不是觉得自己手上又多了把神器？

   3. javascript命令支持的接口中，还有一个参数TLS，该参数封装了一个Threadlocal。 Threadlocal大家并不陌生，他提供了线程局部变量。我们在编写供命令使用的js脚本时也可以使用这个参数。当然你必须非常了解自己所监控的程序的内部线程设计。才能灵活的使用它。

 - 其他样例 [monitor详细样例](https://github.com/chengtongda/greys-anatomy/wiki/Monitor-Command) [watch详细样例](https://github.com/chengtongda/greys-anatomy/wiki/Watch-Command)