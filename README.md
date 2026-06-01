# Number_chase_Game

#include<stdio.h>
#include<conio.h>
#include<iostream.h>
#include<dos.h>
#include<stdlib.h>
#include<graphics.h>
void box()
{
    int row=1,col=1;
    char ch;
    gotoxy(1,1);
    ch=201;
    cout<<ch;
    for(col=2;col<=78;col++)
    {
	gotoxy(col,row);
	ch=205;
	cout<<ch;
    }
    gotoxy(79,1);
    ch=187;
    cout<<ch;
    for(row=2;row<=23;row++)
    {
	gotoxy(col,row);
	ch=186;
	cout<<ch;

    }
    gotoxy(79,24);
    ch=188;
    cout<<ch;
    row=24;
    for(col=78;col>=2;col--)
    {
	gotoxy(col,row);
	ch=205;
	cout<<ch;
    }
    gotoxy(1,24);
    ch=200;
    cout<<ch;
    col=1;
    for(row=23;row>=2;row--)
    {
	gotoxy(col,row);
	ch=186;
	cout<<ch;
    }
    col=65;
    for(row=2;row<=23;row++)
    {
	gotoxy(col,row);
	ch=186;
	cout<<ch;
    }
    gotoxy(65,1);
    ch=203;
    cout<<ch;
    gotoxy(65,24);
    ch=202;
    cout<<ch;
}
void clear(int x,int y)
{
    gotoxy(x,y);
    cout<<" ";
}
void highlight()
{
    gotoxy(27,10);
    cout<<"===============";
    gotoxy(27,15);
    cout<<"===============";
}
void gameover()
{
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    delay(50);
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±    ±±±±±±±±±±±±±±±±±±    ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    delay(50);
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±    ±±±±±±±±±±±±±±±±±±    ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    delay(50);
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±    ±±±±±±±±±±±±±±±±±±    ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    delay(50);
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    delay(50);
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±  ±±±±±±±±±±±±±±±±±±  ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    delay(50);
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±  ±±±±±±±±±±±±±±  ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    delay(50);
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±  ±±±±±±±±±±  ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    delay(50);
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±  ±±±±±±  ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    delay(50);
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±  ±±  ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    delay(50);
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±  ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    delay(50);
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±  ±±  ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    delay(50);
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±  ±±±±±±  ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    delay(50);
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±  ±±±±±±±±±±  ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    delay(50);
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±  ±±±±±±±±±±±±±±  ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    delay(50);
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±  ±±±±±±±±±±±±±±±±±±  ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    delay(50);
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    delay(50);
    printf(" ±±±±±     ±±±± ±±±±   ±±±   ±±     ±±±±±       ±± ±±±±±±± ±±      ±±±    ±±±±±±");
    delay(50);
    printf(" ±±±±±  ±±±±±± ± ±±±  ± ± ±  ±±  ±±±±±±±±  ±±±  ±±± ±±±±± ±±±  ±±±±±±±  ±± ±±±±±");
    delay(50);
    printf(" ±±±±±  ±±±±± ±±± ±±  ±± ±±  ±±     ±±±±±  ±±±  ±±±± ±±± ±±±±      ±±±    ±±±±±±");
    delay(50);
    printf(" ±±±±±  ±  ±±     ±±  ±±±±±  ±±  ±±±±±±±±  ±±±  ±±±±± ± ±±±±±  ±±±±±±±   ±±±±±±±");
    delay(50);
    printf(" ±±±±±     ±± ±±± ±±  ±±±±±  ±±     ±±±±±       ±±±±±± ±±±±±±      ±±±  ± ±±±±±±");
    delay(50);
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
}

void randompos(int &c,int &r,int &n)
{
    randomize();
    c=rand()%64+2;
    if(c>=65)
    {
	c=63;
    }
    r=rand()%22+2;
    n=rand()%9+1;
}
void welcome_screen1()
{
    clrscr();
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    delay(100);
    printf(" ±±±  ±±±±±±±  ±±       ±±  ±±±±±±±±       ±±         ±±   ±±±±±   ±±        ±±±");
    delay(100);
    printf(" ±±±  ±±±±±±±  ±±  ±±±±±±±  ±±±±±±±±  ±±±±±±±  ±±±±±  ±±  ± ±±± ±  ±±  ±±±±±±±±±");
    delay(100);
    printf(" ±±±  ±±±±±±±  ±±  ±±±±±±±  ±±±±±±±±  ±±±±±±±  ±±±±±  ±±  ±± ± ±±  ±±  ±±±±±±±±±");
    delay(100);
    printf(" ±±±  ±±± ±±±  ±±       ±±  ±±±±±±±±  ±±±±±±±  ±±±±±  ±±  ±±± ±±±  ±±        ±±±");
    delay(100);
    printf(" ±±±  ±± ± ±±  ±±  ±±±±±±±  ±±±±±±±±  ±±±±±±±  ±±±±±  ±±  ±±±±±±±  ±±  ±±±±±±±±±");
    delay(100);
    printf(" ±±±  ± ±±± ±  ±±  ±±±±±±±  ±±±±±±±±  ±±±±±±±  ±±±±±  ±±  ±±±±±±±  ±±  ±±±±±±±±±");
    delay(100);
    printf(" ±±±   ±±±±±   ±±       ±±        ±±       ±±         ±±  ±±±±±±±  ±±        ±±±");
    delay(100);
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    delay(100);
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±          ±±         ±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    delay(100);
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±  ±±±±±±  ±±±±±  ±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    delay(100);
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±  ±±±±±±  ±±±±±  ±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    delay(100);
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±  ±±±±±±  ±±±±±  ±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    delay(100);
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±  ±±±±±±  ±±±±±  ±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    delay(100);
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±  ±±±±±±         ±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    delay(100);
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    delay(1000);

}
void welcome_screen2()
{
    clrscr();
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±\n");
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±\n");
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±\n");
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±\n");
    printf(" ±±±±±±±±   ±±±±±±  ±±  ±±±±  ±±   ±±±±±   ±±      ±±±        ±±       ±±±±±±±±\n");
    delay(100);
    printf(" ±±±±±±±±  ± ±±±±±  ±±  ±±±±  ±±  ± ±±± ±  ±±  ±±±± ±±  ±±±±±±±±  ±±±±± ±±±±±±±\n");
    delay(100);
    printf(" ±±±±±±±±  ±± ±±±±  ±±  ±±±±  ±±  ±± ± ±±  ±±  ±±±± ±±  ±±±±±±±±  ±±±±± ±±±±±±±\n");\
    delay(100);
    printf(" ±±±±±±±±  ±±± ±±±  ±±  ±±±±  ±±  ±±± ±±±  ±±      ±±±        ±±       ±±±±±±±±\n");
    delay(100);
    printf(" ±±±±±±±±  ±±±± ±±  ±±  ±±±±  ±±  ±±±±±±±  ±±  ±±±± ±±  ±±±±±±±±  ±  ±±±±±±±±±±\n");
    delay(100);
    printf(" ±±±±±±±±  ±±±±± ±  ±±  ±±±±  ±±  ±±±±±±±  ±±  ±±±± ±±  ±±±±±±±±  ±±  ±±±±±±±±±\n");
    delay(100);
    printf(" ±±±±±±±±  ±±±±±±   ±±        ±±  ±±±±±±±  ±±      ±±±        ±±  ±±±  ±±±±±±±±\n");
    delay(100);
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±\n");
    delay(100);
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±\n");
    delay(100);
    printf(" ±±±±±±±±±±±±±±±±±±±±        ±±  ±±±±±  ±±±±±±± ±±±±±        ±±        ±±±±±±±±\n");
    delay(100);
    printf(" ±±±±±±±±±±±±±±±±±±±±  ±±±±±±±±  ±±±±±  ±±±±±± ± ±±±±  ±±±±±±±±  ±±±±±±±±±±±±±±\n");
    delay(100);
    printf(" ±±±±±±±±±±±±±±±±±±±±  ±±±±±±±±  ±±±±±  ±±±±± ±±± ±±±  ±±±±±±±±  ±±±±±±±±±±±±±±\n");
    delay(100);
    printf(" ±±±±±±±±±±±±±±±±±±±±  ±±±±±±±±         ±±±± ±±±±± ±±        ±±        ±±±±±±±±\n");
    delay(100);
    printf(" ±±±±±±±±±±±±±±±±±±±±  ±±±±±±±±  ±±±±±  ±±±±       ±±±±±±±±  ±±  ±±±±±±±±±±±±±±\n");
    delay(100);
    printf(" ±±±±±±±±±±±±±±±±±±±±  ±±±±±±±±  ±±±±±  ±±±± ±±±±± ±±±±±±±±  ±±  ±±±±±±±±±±±±±±\n");
    delay(100);
    printf(" ±±±±±±±±±±±±±±±±±±±±        ±±  ±±±±±  ±±±± ±±±±± ±±        ±±        ±±±±±±±±\n");
    delay(100);
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±\n");
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±\n");
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    printf(" ±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±±");
    delay(1000);
}

void instructions()
{
    int x,y;
    char ch;
    gotoxy(66,2);
    ch=30;
    cout<<"UP:"<<ch;
    gotoxy(66,4);
    ch=31;
    cout<<"DOWN:"<<ch;
    gotoxy(66,6);
    ch=16;
    cout<<"RIGHT:"<<ch;
    gotoxy(66,8);
    ch=17;
    cout<<"LEFT :"<<ch;
    gotoxy(66,10);
    cout<<"esc :  EXIT";
    gotoxy(66,12);
    ch=2;
    cout<<"GAME OVER :"<<ch;
}


void beginner()

{
    int pos[2];
    int x=2,y=2,col,row,num,count=0;
    int k=0;
    char ch,c;
    randompos(col,row,num);
    gotoxy(col,row);
    cout<<num;
    while(1)
    {
	ch=177;
	gotoxy(x,y);
	cout<<ch;
	instructions();
	if(count>=0)
	{
	    gotoxy(66,15);
	    cout<<"SPEED LVL:";
	    if(count<15)
	    {
		gotoxy(76,15);
		cout<<"1";
		delay(120);
	    }
	    else if(count<30)
	    {
		gotoxy(76,15);
		cout<<"2";
		delay(100);
	    }
	    else if(count<45)
	    {
		gotoxy(76,15);
		cout<<"3";
		delay(80);
	    }
	    else
	    {
		gotoxy(76,15);
		cout<<"4";
		delay(60);
	    }
	}
	if(kbhit())
	{
	    k=getch();
	}
	if(k==27)
	{
	    break;

	}
	if(k==72||k==119)
	{
	    y--;
	    clear(x,y+1);
	    c=k;
	}
	if(k==80||k==115)
	{
	    y++;
	    clear(x,y-1);
	    c=k;
	}
	if(k==75||k==97)
	{
	    x--;
	    clear(x+1,y);
	    c=k;

	}
	if(k==77||k==100)
	{
	    x++;
	    clear(x-1,y);
	    c=k;
	}
	if(x>64)
	{
	    x=2;
	    clear(78,y);
	}
	if(y>23)
	{
	    y=2;
	    clear(x,23);
	}
	if(x<2)
	{
	    x=64;
	    clear(2,y);
	}
	if(y<2)
	{
	    y=23;
	    clear(x,2);
	}
	if(x==col && y==row)
	{
	   count+=num;
	   randompos(col,row,num);
	   gotoxy(col,row);
	   cout<<num;
	}
	else
	{
	    k=c;
	}
	gotoxy(66,17);
	cout<<"YOUR SCORE:";
	gotoxy(77,17);
	cout<<count;
	char check;
	if(count>=60)
	{
	     clrscr();
	     box();
	     gotoxy(20,15);
	     cout<<"Beginner lvl completed" ;
	     delay(2000);
	     break;
	}
    }
}
void ihurdles()
{
    gotoxy(25,9);
    cout<<"";
    gotoxy(25,13);
    cout<<"";
    gotoxy(2,2);
    cout<<"";
    gotoxy(54,2);
    cout<<"";
    gotoxy(2,23);
    cout<<"";
    gotoxy(54,23);
    cout<<"";
    for(int l=2;l<9;l++)
    {
	gotoxy(2,l);
	cout<<"";
    }
    for(int i=2;i<9;i++)
    {
	gotoxy(64,i);
	cout<<"";
    }
    for(int j=17;j<23;j++)
    {
	gotoxy(2,j);
	cout<<"";
    }
    for(int k=17;k<23;k++)
    {
	gotoxy(64,k);
	cout<<"";
    }
}
void intermediate()
{
    ihurdles();
    int pos[2];
    int i,x=3,y=3,flag=0,col,row,num,count=0;
    int k=0;
    char ch,c;
    randompos(col,row,num);
    gotoxy(col,row);
    cout<<num;
    while(1)
    {
	ch=177;
	gotoxy(x,y);
	cout<<ch;
	instructions();
	if(count>=0)
	{
	    gotoxy(66,15);
	    cout<<"SPEED LVL:";
	    if(count<15)
	    {
		gotoxy(76,15);
		cout<<"1";
		delay(110);
	    }
	    else if(count<30)
	    {
		gotoxy(76,15);
		cout<<"2";
		delay(100);
	    }
	    else if(count<45)
	    {
		gotoxy(76,15);
		cout<<"3";
		delay(90);
	    }
	    else
	    {
		gotoxy(76,15);
		cout<<"4";
		delay(80);
	    }
	}
	if(kbhit())
	{
	    k=getch();
	}
	for(i=25;i<36;i++)
	{
	    if(x==i&&y==9)
	    {

		clrscr();
		gameover();
		delay(2000);
		flag=1;
		break;

	    }
	    if(col==i&&row==9)
	    {
		while(1)
		{
		    gotoxy(col,row);
		    cout<<"";
		    randompos(col,row,num);
		    gotoxy(col,row);
		    cout<<num;
		    if(col!=i&&row!=9)
		    {
			break;
		    }
		}
	    }
	}
	for(i=25;i<36;i++)
	{
	    if(x==i&&y==13)
	    {

		clrscr();
		gameover();
		flag=1;
		break;

	    }
	    if(col==i&&row==13)
	    {
		while(1)
		{
		    gotoxy(col,row);
		    cout<<"";
		    randompos(col,row,num);
		    gotoxy(col,row);
		    cout<<num;
		    if(col!=i&&row!=13)
		    {
			break;
		    }
		}
	    }
	}
	for(i=2;i<=12;i++)
	{
	    if(x==i&&y==2)
	    {
		clrscr();
		gameover();
		delay(2000);
		flag=1;
		break;
	    }
	    if(col==i&&row==2)
	    {
		while(1)
		{
		    gotoxy(col,row);
		    cout<<"";
		    randompos(col,row,num);
		    gotoxy(col,row);
		    cout<<num;
		    if(col!=i&&row!=2)
		    {
			break;
		    }
		}
	    }
	}
	for(i=54;i<=64;i++)
	{
	    if(x==i&&y==2)
	    {
		clrscr();
		gameover();
		delay(2000);
		flag=1;
		break;

	    }
	    if(col==i&&row==2)
	    {
		while(1)
		{
		    gotoxy(col,row);
		    cout<<"";
		    randompos(col,row,num);
		    gotoxy(col,row);
		    cout<<num;
		    if(col!=i&&row!=2)
		    {
			break;
		    }
		}
	    }
	}
	for(i=2;i<=12;i++)
	{
	    if(x==i&&y==23)
	    {
		clrscr();
		gameover();
		delay(2000);
		flag=1;
		break;

	    }
	    if(col==i&&row==23)
	    {
		while(1)
		{
		    gotoxy(col,row);
		    cout<<"";
		    randompos(col,row,num);
		    gotoxy(col,row);
		    cout<<num;
		    if(col!=i&&row!=23)
		    {
			break;
		    }
		}
	    }
	}
	for(i=54;i<=64;i++)
	{
	    if(x==i&&y==23)
	    {
		clrscr();
		gameover();
		delay(2000);
		flag=1;
		break;

	    }
	    if(col==i&&row==23)
	    {
		while(1)
		{
		    gotoxy(col,row);
		    cout<<"";
		    randompos(col,row,num);
		    gotoxy(col,row);
		    cout<<num;
		    if(col!=i&&row!=23)
		    {
			break;
		    }
		}
	    }
	}
	for(i=2;i<9;i++)
	{
	    if(x==2&&y==i)
	    {
		clrscr();
		gameover();
		delay(2000);
		flag=1;
		break;

	    }
	    if(col==2&&row==i)
	    {
		while(1)
		{
		    gotoxy(col,row);
		    cout<<"";
		    randompos(col,row,num);
		    gotoxy(col,row);
		    cout<<num;
		    if(col!=2&&row!=i)
		    {
			break;
		    }
		}
	    }
	}
	for(i=17;i<23;i++)
	{
	    if(x==2&&y==i)
	    {
		clrscr();
		gameover();
		delay(2000);
		flag=1;
		break;

	    }
	    if(col==2&&row==i)
	    {
		while(1)
		{
		    gotoxy(col,row);
		    cout<<"";
		    randompos(col,row,num);
		    gotoxy(col,row);
		    cout<<num;
		    if(col!=2&&row!=i)
		    {
			break;
		    }
		}
	    }
	}
	for(i=2;i<9;i++)
	{
	    if(x==64&&y==i)
	    {
		clrscr();
		gameover();
		delay(2000);
		flag=1;
		break;

	    }
	    if(col==64&&row==i)
	    {
		while(1)
		{
		    gotoxy(col,row);
		    cout<<"";
		    randompos(col,row,num);
		    gotoxy(col,row);
		    cout<<num;
		    if(col!=64&&row!=i)
		    {
			break;
		    }
		}
	    }
	}
	for(i=17;i<23;i++)
	{
	    if(x==64&&y==i)
	    {
		clrscr();
		gameover();
		delay(2000);
		flag=1;
		break;

	    }
	    if(col==64&&row==i)
	    {
		while(1)
		{
		    gotoxy(col,row);
		    cout<<"";
		    randompos(col,row,num);
		    gotoxy(col,row);
		    cout<<num;
		    if(col!=64&&row!=i)
		    {
			break;
		    }
		}
	    }
	}
	if(flag==1)
	{
	    break;
	}
	if(k==27)
	{
	    break;

	}
	if(k==72||k==119)
	{
	    y--;
	    clear(x,y+1);
	    c=k;
	}
	if(k==80||k==115)
	{
	    y++;
	    clear(x,y-1);
	    c=k;
	}
	if(k==75||k==97)
	{
	    x--;
	    clear(x+1,y);
	    c=k;

	}
	if(k==77||k==100)
	{
	    x++;
	    clear(x-1,y);
	    c=k;
	}
	if(x>64)
	{
	    x=2;
	    clear(78,y);
	}
	if(y>23)
	{
	    y=2;
	    clear(x,23);
	}
	if(x<2)
	{
	    x=64;
	    clear(2,y);
	}
	if(y<2)
	{
	    y=23;
	    clear(x,2);
	}
	if(x==col && y==row)
	{
	   count+=num;
	   randompos(col,row,num);
	   gotoxy(col,row);
	   cout<<num;
	}
	else
	{
	    k=c;
	}
	gotoxy(66,17);
	cout<<"YOUR SCORE:";
	gotoxy(77,17);
	cout<<count;
	char check;
	if(count>=60)
	{
	     clrscr();
	     box();
	     gotoxy(20,15);
	     cout<<"Intermediate lvl completed" ;
	     delay(2000);
	     break;
	}
	box();
    }
}
void ahurdles()
{

    for(int l=2;l<11;l++)
    {
	gotoxy(15,l);
	cout<<"";
    }
    for(int i=2;i<11;i++)
    {
	gotoxy(50,i);
	cout<<"";
    }
    for(int j=15;j<24;j++)
    {
	gotoxy(8,j);
	cout<<"";
    }
    for(int k=15;k<24;k++)
    {
	gotoxy(40,k);
	cout<<"";
    }
    for(i=2;i<65;i++)
    {
	if(i<=22)
	{
	    gotoxy(i,2);
	    cout<<"";
	    gotoxy(i,23);
	    cout<<"";
	    gotoxy(2,i);
	    cout<<"";
	    gotoxy(64,i);
	    cout<<"";
	}
	else
	{
	    gotoxy(i,2);
	    cout<<"";
	    gotoxy(i,23);
	    cout<<"";
	}
    }
}
void advance()
{
    ahurdles();
    int pos[2];
    int i,x=3,y=3,flag=0,col,row,num,count=0;
    int k=0;
    char ch,c;
    randompos(col,row,num);
    gotoxy(col,row);
    cout<<num;
    while(1)
    {
	ch=177;
	gotoxy(x,y);
	cout<<ch;
	instructions();
	delay(70);
	if(kbhit())
	{
	    k=getch();
	}
	for(i=3;i<11;i++)
	{
	    if(x==15&&y==i)
	    {
		clrscr();
		gameover();
		delay(2000);
		flag=1;
		break;

	    }
	    if(col==15&&row==i)
	    {
		while(1)
		{
		    gotoxy(col,row);
		    cout<<"";
		    randompos(col,row,num);
		    gotoxy(col,row);
		    cout<<num;
		    if(col!=15&&row!=i)
		    {
			break;
		    }
		}
	    }
	}
	for(i=15;i<23;i++)
	{
	    if(x==8&&y==i)
	    {
		clrscr();
		gameover();
		delay(2000);
		flag=1;
		break;

	    }
	    if(col==8&&row==i)
	    {
		while(1)
		{
		    gotoxy(col,row);
		    cout<<"";
		    randompos(col,row,num);
		    gotoxy(col,row);
		    cout<<num;
		    if(col!=8&&row!=i)
		    {
			break;
		    }
		}
	    }
	}
	for(i=2;i<11;i++)
	{
	    if(x==50&&y==i)
	    {
		clrscr();
		gameover();
		delay(2000);
		flag=1;
		break;

	    }
	    if(col==50&&row==i)
	    {
		while(1)
		{
		    gotoxy(col,row);
		    cout<<"";
		    randompos(col,row,num);
		    gotoxy(col,row);
		    cout<<num;
		    if(col!=50&&row!=i)
		    {
			break;
		    }
		}
	    }
	}
	for(i=15;i<24;i++)
	{
	    if(x==40&&y==i)
	    {
		clrscr();
		gameover();
		delay(2000);
		flag=1;
		break;

	    }
	    if(col==40&&row==i)
	    {
		while(1)
		{
		    gotoxy(col,row);
		    cout<<"";
		    randompos(col,row,num);
		    gotoxy(col,row);
		    cout<<num;
		    if(col!=40&&row!=i)
		    {
			break;
		    }
		}
	    }
	}
	if(flag==1)
	{
	    break;
	}
	if(k==27)
	{
	    break;

	}
	if(k==72||k==119)
	{
	    y--;
	    clear(x,y+1);
	    c=k;
	}
	if(k==80||k==115)
	{
	    y++;
	    clear(x,y-1);
	    c=k;
	}
	if(k==75||k==97)
	{
	    x--;
	    clear(x+1,y);
	    c=k;

	}
	if(k==77||k==100)
	{
	    x++;
	    clear(x-1,y);
	    c=k;
	}
	if(x>63)
	{
	    if(col==64)
	    {
		while(1)
		{
		    gotoxy(col,row);
		    cout<<"";
		    randompos(col,row,num);
		    gotoxy(col,row);
		    cout<<num;
		    if(col!=64)
		    {
			break;
		    }
		}
	    }
	    else
	    {
		clrscr();

		gameover();
		delay(2000);
		break;
	    }
	}
	if(y>=23)
	{
	    if(row==23)
	    {
		while(1)
		{
		    gotoxy(col,row);
		    cout<<"";
		    randompos(col,row,num);
		    gotoxy(col,row);
		    cout<<num;
		    if(row!=23)
		    {
			break;
		    }
		}
	    }
	    else
	    {
		clrscr();
		gameover();
		delay(2000);
		 break;
	    }
	}
	if(x<=2)
	{
	    if(col==2)
	    {
		while(1)
		{
		    gotoxy(col,row);
		    cout<<"";
		    randompos(col,row,num);
		    gotoxy(col,row);
		    cout<<num;
		    if(col!=2)
		    {
			break;
		    }
		}
	    }
	    else
	    {
		clrscr();
		gameover();
		delay(2000);
		break;
	    }
	}
	if(y<=2)
	{
	    if(row==2)
	    {
		while(1)
		{
		    gotoxy(col,row);
		    cout<<"";
		    randompos(col,row,num);
		    gotoxy(col,row);
		    cout<<num;
		    if(row!=2)
		    {
			break;
		    }
		}
	    }
	   else
	   {
		clrscr();
		gameover();
		delay(2000);
		break;
	   }
	}
	if(x==col && y==row)
	{
	   count+=num;
	   randompos(col,row,num);
	   gotoxy(col,row);
	   cout<<num;
	}
	else
	{
	    k=c;
	}
	gotoxy(66,17);
	cout<<"YOUR SCORE:";
	gotoxy(77,17);
	cout<<count;
	box();
    }
}
void end_screen()
{
    clrscr();
    textcolor(15);
    int x,y;
    for(x=1;x<=79;x++)
    {
	gotoxy(x,1);
	cprintf("%c",2);
	gotoxy(x,24);
	cprintf("%c",2);
    }
    for(y=1;y<=24;y++)
    {
	gotoxy(1,y);
	cprintf("%c",2);
	gotoxy(79,y);
	cprintf("%c",2);
    }
    gotoxy(29,7);
    cprintf("THANKS FOR USING");
    gotoxy(35,10);
    cprintf("THIS");
    gotoxy(27,13);
    cprintf("SOFTWARE - NUMBER CHASE");
    gotoxy(60,16);
    cprintf("DEVELOPED BY");
    gotoxy(60,18);
    cprintf("VINAY KUMAR");
    gotoxy(62,20);
    cprintf("GUIDED BY");
    gotoxy(58,22);
    cprintf("MR. ASHOK BHARDWAJ");
    delay(1500);
    textcolor(7+128);
    gotoxy(30,23);
    cprintf("Press esc to Exit");
}

void main()
{
    clrscr();
    char choice;
    textbackground(12);
    welcome_screen1();
    delay(600);
    welcome_screen2();
    delay(600);
    while(1)
    {
	clrscr();
	box();
	gotoxy(5,8);
	cout<<"          1.         B E G I N N E R";
	gotoxy(5,10);
	cout<<"          2.     I N T E R M E D I A T E";
	gotoxy(5,12);
	cout<<"          3.         A D V A N C E D";
	gotoxy(43,22);
	cout<<"Press esc to exit";
	gotoxy(5,15);
	cout<<"                      Your choice?";
	choice=getche();
	clrscr();
	box();
	if(choice=='1')
	{
	    clrscr();
	    box();
	    beginner();
	}
	if(choice=='2')
	{
	    intermediate();
	}
	if(choice=='3')
	{
	    advance();
	}
	if(choice==27)
	{
	    end_screen();
	    getch();
	    break;
	}
    }
}

