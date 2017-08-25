# 地址：
## http://blog.csdn.net/hj7jay/article/details/53198036

# 自己写的代码解决方案：
![](https://github.com/lbjfish/learn/blob/master/lee20170824/images/ajaxyibu.PNG)
`var dd = ['one','two','three','four','five','six','seven','eight'];` <br/>
	`var getAjax = function(URL){`              <br/>
		`var def = $.Deferred();`         <br/>
		`$.ajax(URL,{async:true}).done(function(data){`      <br/>
			`def.resolve(data);`<br/>
		`});`<br/>
		`return def.promise();`<br/>
	`}`<br/>
	`var request = {`<br/>
		`abc : function(){`<br/>
			`return getAjax('abc.json');`<br/>
		`},`<br/>
		`def : function(){`<br/>
			`return getAjax('def.json');`<br/>
		`}`<br/>
	`};`<br/>
`$.when(request.abc()).then(function(data){`<br/>
			`var tt = 0;`<br/>
			`$.each(data,function(i,v){`<br/>
				`console.log(v);`<br/>
				`tt += v.age;`<br/>
			`});`<br/>
			`console.log(tt);`<br/>
			`return tt;`<br/>
		`}); `<br/>