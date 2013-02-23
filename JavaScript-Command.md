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
function before(p,o,t){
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