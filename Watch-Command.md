- 本节为您介绍Watch命令的基本使用方法.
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

 - watch命令

    1.样例代码执行起来之后，每次加减的数值都是随机的，如果这是一个线上系统，我们可能需要观测每次加数时随机出来的数字到底是多少？watch命令则可以帮到你。
```
ga?>watch -class .*GreysCase.* -method .*executePlus.* -exp p.parameters[0].count -watch-point before 
---------------------------------------------------------------
done. probe:c-Cnt=2,m-Cnt=2

5
48
7
3
8
9
2
23
1
```
这样，我们看到了每次执行executePlus方法时，传入的参数。 其中表达式 p.parameters[0].count 表示了该方法被调用时的第一个参数的count字段。 （注意：exp参数为需要观测的表达式，该表达式为js表达式。可以怎么用你懂得^_^）

请记住，因为底层实现的原因，请一定要以p.开头哦～
```
p.parameters[0] - 第1个入参
p.parameters[1] - 第2个入参...依此类推
p.returnObj - 返回值
p.throwException - 抛出的异常
```

 - 其他样例 [monitor详细样例](https://github.com/chengtongda/greys-anatomy/wiki/Monitor-Command) [javascript详细样例](https://github.com/chengtongda/greys-anatomy/wiki/JavaScript-Command)