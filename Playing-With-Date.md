
<code><pre>String ab = "08122021";
	DateFormat df = new SimpleDateFormat("ddMMyyyy");
	Date date = df.parse(ab);
	System.out.println(date);
	Date d = new Date();
//	System.out.println(d);
	//d = df.parse(df.format(d));
String z =	FastDateFormat.getInstance("ddMMyyyy").format(d);
	//DateUtils.format("ddMMyyyy", d);
	System.out.println(z);
	}
</pre></code>