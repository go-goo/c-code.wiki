#define _CRT_SECURE_NO_WARNINGS 1
#include <stdio.h>


//int main()
//{
//	int age =10;  
//	if(age<18)    //只含if的判段语句。
//		printf("未成年\n");
//	return 0;
//}


//int main()
//{
//	int age =10;
//	if(age<18)      //含if...else的判段语句。
//		printf("未成年\n");
//	else
//		printf("成年\n");
//	return 0;
//}



//int main()
//{
//	int age =99;
//	if(age<18)
//		printf("未成年\n");
//	else if(age>=18&&age<30)  //(18<=age<30)错误写法，正确写法为（age>=18&&age<30）
//		printf("青年\n");
//	else if(age>=30&&age<50)  //含if..else if...else的if语句
//		printf("壮年\n");
//	else if (age>=50&&age<90)
//		printf("老年\n");
//	else                      //可自行选择去留
//		printf("百岁老人\n");
//	return 0;
//}



////-------------------------------------------输出1-100的奇数-----------------------------------------------
//int main()
//{
//	int a=1;
//	
//	while(a<=100)
//	{
//		if(a%2==1)
//		printf("奇数=%d\n",a);
//	a++;
//	}	
//
//	return 0;
//}





//----------------------------------------------switch....case....break  语句--------------------------------------------------------


//int main()
//{
//	int day=0;
//	scanf("%d",&day);
//	switch(day)                    //()内只能是整形
//	{
//	case 1:
//		printf("星期一");
//		break;
//	case 2:
//		printf("星期二");
//		break;
//	case 3:
//		printf("星期三");
//		break;
//	case 4:
//		printf("星期四");
//		break;
//	case 5:
//		printf("星期五");
//		break;
//	case 6:
//		printf("星期六");
//		break;
//	case 7:
//		printf("星期日");
//		break;
//	}
//	return 0;
//}




//int main()
//{
//	int day=0;
//	scanf("%d",&day);
//	switch(day)                    //()内只能是整形
//	{
//	case 1:	
//	case 2:
//	case 3:
//	case 4:
//	case 5:
//		printf("工作日\n");
//		break;
//	case 6:
//	case 7:
//		printf("休息日\n");
//		break;
//	default:
//		printf("输入错误\n");            //可去可留   
//		break;
//	}
//	return 0;
//}






//





//---------------------------------------while()循环语句------------------------------------------


int main()
{
	int a=0;
	while(a<10)
	{
		a++;
		printf("%d\n",a);
	
	}

	return 0;
}