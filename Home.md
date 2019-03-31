Welcome to the HDUOJ wiki!
# 线段树基础习题

标签（空格分隔）： ACM数据结构

---

 - **线段树维护区间最值及单点更新：**[buctoj3414][1]
[题解](#jump0)
 - **线段树维护区间和及单点更新**：[hdu1166][2]
[题解](#jump1)
 - **线段树维护区间最值和单点更新**：[hdu1754][3]
[题解](#jump2)
 - **线段树维护区间和及区间更新**：[poj3468][4]
[题解](#jump3)
 - **线段树维护区间和及区间更新**：[hdu1698][5]
[题解](#jump4)
 - **线段树维护区间最大值和最小值**：[poj3264][6]
[题解](#jump5)
 - **线段树"特殊的区间更新"**：[hdu4027][7](The 36th ACM/ICPC Asia Regional Shanghai Site —— Online Contest )
[题解](#jump6)
 - **线段树区间更新+计数：**[zoj1610][8]
[题解](#jump7)
 - **线段树的区间更新+dfs序：**[hdu3974][9]
[题解](#jump8)
 - **线段树+二分查找：**[hdu4614][10](2013 Multi-University Training Contest 2 )
[题解](#jump9)
 - **线段树+离线：**[hdu3333][11]
[题解](#jump10)
 - **线段树+离线：**[hdu4630][12]
[题解](#jump11)
 - **线段树+离散化：**[hdu4325][13]
[题解](#jump12)

----------


><span id="jump0">**buctoj3414题解**</span>
这道题由于询问次数太多，达到了$10^6$的级别，而且每次要询问满足a[i]<=c的条件的最大的i，但时限只有**1s**。在一秒的时限下，复杂度是$O(10^8)$现在的评测机一般是能够接受的（常数太大可能也过不了）。所以回答每一次询问的复杂度要降到$O(100)$以下，所以无论是从1遍历到n，还是从n遍历到1来寻找满足a[i]<=c的条件的最大的i的做法都会$tle$。
我们考虑线段树的做法，用线段树维护区间的最小值。例如，我们把一段区间分为$[l,mid],[mid+1,r]$，当区间$[mid+1,r]$中的最小值$Min$满足$Min<=c$时，我们就不需要查找$[l,mid]$区间了，即使在区间$[l,mid]$有元素$a[i]$满足$a[i]<=c$，那也一定不是我们要的答案，因为我们询问的是满足$a[i]<=c$的条件的最大的$i$。
所以我们根据输入的序列建树，然后维护区间的最小值，每次询问都优先寻找右子节点，如果右边的最小值$Min_r<=c$，那直接到右子节点寻找即可，如果右边的最小值$Min_r>c$，那我们再看左边的最小值$Min_l$是否小于等于$c$，如果满足条件，我们就去寻找左子节点，然后一直递归查询到叶子节点即可。如果整个区间的最小值都大于$c$，那直接输出**-1**即可。然后其它的就是线段树的单点更新了，在这里就不再赘述了。(时间复杂度$O(mlog_2(n))$)

```c++
#include<iostream>
#include<algorithm>
#include<cstring>
#include<string>
#include<cmath>
#include<queue>
#include<stack>
#include<set>
#include<vector>
#include<cstdio>
#include<cstdlib>
#include<map>
#include<deque>
#include<limits.h>
#include<bitset>
#include<ctime>

#define deb(x) cout<<"#---"<<#x<<"=="<<x<<endl

using namespace std;

const long double PI=acos(-1.0); 
const long double eps=1e-6;
const long long maxw=1e17+10;

typedef long long ll;
typedef pair<int,int> pii;
/*head------[@cordercorder]*/

const int maxn=1e5+10;

int Min[maxn<<2];
int a[maxn];
int n,m;

void create(int rt,int l,int r){
	if(l==r){
		Min[rt]=a[l];
		return ;
	}
	int mid=(l+r)>>1;
	create(rt<<1,l,mid);
	create(rt<<1|1,mid+1,r);
	Min[rt]=min(Min[rt<<1],Min[rt<<1|1]);
}

void update(int rt,int l,int r,int X,int val){
	if(l==r){
		Min[rt]=val;
		return ;
	}
	int mid=(l+r)>>1;
	if(X<=mid){
		update(rt<<1,l,mid,X,val);
	}
	else{
		update(rt<<1|1,mid+1,r,X,val);
	}
	Min[rt]=min(Min[rt<<1],Min[rt<<1|1]);
}

int query(int rt,int l,int r,int val){
	if(l==r){
		return l;
	}
	int mid=(l+r)>>1;
	if(val>=Min[rt<<1|1]){
		return query(rt<<1|1,mid+1,r,val);
	}
	else{
		return query(rt<<1,l,mid,val);
	}
}

int main(void){
	int tmp,x,y;
	while(scanf("%d %d",&n,&m)!=EOF){
		for(int i=1;i<=n;i++){
			scanf("%d",&a[i]);
		}
		create(1,1,n);
		while(m--){
			scanf("%d",&tmp);
			if(tmp==1){
				scanf("%d %d",&x,&y);
				update(1,1,n,x,y);
			}
			else{
				scanf("%d",&x);
				if(x<Min[1]){
					puts("-1");
					continue;
				}
				printf("%d\n",query(1,1,n,x));
			}
		}
	}
	return 0;
}
```
 
><span id="jump1">**hdu1166题解**</span>
线段树的单点修改和区间查询，用线段树维护区间和，按照题意直接模拟即可，单次询问和修改的时间复杂度均为$O(log_2(n))$

```c++
#include<iostream>
#include<algorithm>
#include<cstring>
#include<string>
#include<cmath>
#include<queue>
#include<stack>
#include<set>
#include<vector>
#include<cstdio>
#include<cstdlib>
#include<map>
#include<deque>
#include<limits.h>
#include<bitset>
#include<ctime>

#define deb(x) cout<<"#---"<<#x<<"=="<<x<<endl

using namespace std;

const long double PI=acos(-1.0); 
const long double eps=1e-6;
const long long maxw=1e17+10;

typedef long long ll;
typedef pair<int,int> pii;
/*head------[@cordercorder]*/

const int maxn=5e4+10;

int T[maxn<<2];
int n,a[maxn];
int t;

void create(int rt,int l,int r){
	if(l==r){
		T[rt]=a[l];
		return ;
	}
	int mid=(l+r)>>1;
	create(rt<<1,l,mid);
	create(rt<<1|1,mid+1,r);
	T[rt]=T[rt<<1]+T[rt<<1|1];
}

void update(int rt,int l,int r,int pos,int val){
	if(l==r){
		T[rt]+=val;
		return ;
	}
	int mid=(l+r)>>1;
	if(pos<=mid){
		update(rt<<1,l,mid,pos,val);
	}
	else{
		update(rt<<1|1,mid+1,r,pos,val);
	}
	T[rt]=T[rt<<1]+T[rt<<1|1];
}

int query(int rt,int l,int r,int L,int R){
	if(l==L&&R==r){
		return T[rt];
	}
	int mid=(l+r)>>1;
	if(R<=mid){
		return query(rt<<1,l,mid,L,R);
	}
	else if(L>mid){
		return query(rt<<1|1,mid+1,r,L,R);
	}
	else{
		return query(rt<<1,l,mid,L,mid)+query(rt<<1|1,mid+1,r,mid+1,R);
	}
}

int main(void){
	char s[10];
	int x,y;
	scanf("%d",&t);
	for(int k=1;k<=t;k++){
		scanf("%d",&n);
		for(int i=1;i<=n;i++){
			scanf("%d",&a[i]);
		}
		create(1,1,n);
		printf("Case %d:\n",k);
		while(scanf("%s",s)){
			if(s[0]=='A'){
				scanf("%d %d",&x,&y);
				update(1,1,n,x,y);
			}
			else if(s[0]=='S'){
				scanf("%d %d",&x,&y);
				update(1,1,n,x,-y);
			}
			else if(s[0]=='Q'){
				scanf("%d %d",&x,&y);
				printf("%d\n",query(1,1,n,x,y));
			}
			else if(s[0]=='E'){
				break;
			}
		}
	}
	return 0;
}
```

><span id="jump2">**hdu1754题解**</span>
用线段树维护分数的区间最大值，按照题意直接模拟即可，单次询问和修改的时间复杂度均为$O(log_2(n))$

```c++
#include<iostream>
#include<algorithm>
#include<cstring>
#include<string>
#include<cmath>
#include<queue>
#include<stack>
#include<set>
#include<vector>
#include<cstdio>
#include<cstdlib>
#include<map>
#include<deque>
#include<limits.h>
#include<bitset>
#include<ctime>

#define deb(x) cout<<"#---"<<#x<<"=="<<x<<endl

using namespace std;

const long double PI=acos(-1.0); 
const long double eps=1e-6;
const long long maxw=1e17+10;

typedef long long ll;
typedef pair<int,int> pii;
/*head------[@cordercorder]*/

const int maxn=2e5+10;

struct SegTree{
	int t[maxn<<2];
	int n,m;
	int a[maxn];
	void create(int rt,int l,int r){
		if(l==r){
			t[rt]=a[l];
			return ;
		}
		int mid=(l+r)>>1;
		create(rt<<1,l,mid);
		create(rt<<1|1,mid+1,r);
		t[rt]=max(t[rt<<1],t[rt<<1|1]);
	}
	void update(int rt,int l,int r,int pos,int val){
		if(l==r){
			t[rt]=val;
			return ;
		}
		int mid=(l+r)>>1;
		if(pos<=mid){
			update(rt<<1,l,mid,pos,val);
		}
		else{
			update(rt<<1|1,mid+1,r,pos,val);
		}
		t[rt]=max(t[rt<<1],t[rt<<1|1]);
	}
	int query(int rt,int l,int r,int L,int R){
		if(l==L&&r==R){
			return t[rt];
		}
		int mid=(l+r)>>1;
		if(R<=mid){
			return query(rt<<1,l,mid,L,R);
		}
		else if(L>mid){
			return query(rt<<1|1,mid+1,r,L,R);
		}
		else{
			return max(query(rt<<1,l,mid,L,mid),query(rt<<1|1,mid+1,r,mid+1,R));
		}
	}
}T;

int main(void){
	char s[5];
	int a,b;
	while(scanf("%d %d",&T.n,&T.m)!=EOF){
		for(int i=1;i<=T.n;i++){
			scanf("%d",&T.a[i]);
		}
		T.create(1,1,T.n);
		for(int i=1;i<=T.m;i++){
			scanf("%s %d %d",s,&a,&b);
			if(s[0]=='Q'){
				printf("%d\n",T.query(1,1,T.n,a,b));
			}
			else{
				T.update(1,1,T.n,a,b);
			}
		}
	}
	return 0;
}
```

><span id="jump3">**poj3468题解**</span>
线段树的区间修改和区间查询，按照题意直接模拟即可。
线段树的区间修改运用了$lazy$标记的思想，把子节点的修改信息存在了父节点，这样的话我们在下一次修改或查询时可以顺便把存在父节点上的修改信息向下传递给子节点，避免了每次区间修改都要修改到线段树的叶子节点，使得单次询问和修改的时间复杂度仍然为$O(log_2(n))$。
如果每次更新都要修改到叶子节点，那么线段树的区间修改的时间复杂度会变为$O(nlog_2(n))$，还不如直接暴力的$O(n)做法$。


```c++
#include<iostream>
#include<algorithm>
#include<cstring>
#include<string>
#include<cmath>
#include<queue>
#include<stack>
#include<set>
#include<vector>
#include<cstdio>
#include<cstdlib>
#include<map>
#include<deque>
#include<limits.h>
#include<bitset>
#include<ctime>

#define deb(x) cout<<"#---"<<#x<<"=="<<x<<endl

using namespace std;

const long double PI=acos(-1.0); 
const long double eps=1e-6;
const long long maxw=1e17+10;

typedef long long ll;
typedef pair<int,int> pii;
/*head------[@cordercorder]*/

const int maxn=1e5+10;

ll T[maxn<<2],add[maxn<<2];
bool isv[maxn<<2];
ll n,q;
ll res[maxn];

void create(ll rt,ll l,ll r){
	if(l==r){
		T[rt]=res[l];
		return ;
	}
	ll mid=(l+r)>>1;
	create(rt<<1,l,mid);
	create(rt<<1|1,mid+1,r);
	T[rt]=T[rt<<1]+T[rt<<1|1];
}

void pushdown(ll rt,ll l,ll r){
	if(isv[rt]){
		ll mid=(l+r)>>1;
		T[rt<<1]+=(mid-l+1)*add[rt];
		T[rt<<1|1]+=(r-mid)*add[rt];
		add[rt<<1]+=add[rt];
		add[rt<<1|1]+=add[rt];
		isv[rt<<1]=isv[rt];
		isv[rt<<1|1]=isv[rt];
		add[rt]=0;
		isv[rt]=0;
	}
}

void update(ll rt,ll l,ll r,ll L,ll R,ll val){
	if(l==L&&R==r){
		T[rt]+=val*(r-l+1);
		add[rt]+=val;
		isv[rt]=1;
		return ;
	}
	pushdown(rt,l,r);
	ll mid=(l+r)>>1;
	if(R<=mid){
		update(rt<<1,l,mid,L,R,val);
	}
	else if(L>mid){
		update(rt<<1|1,mid+1,r,L,R,val);
	}
	else{
		update(rt<<1,l,mid,L,mid,val);
		update(rt<<1|1,mid+1,r,mid+1,R,val);
	}
	T[rt]=T[rt<<1]+T[rt<<1|1]; 
}

ll query(ll rt,ll l,ll r,ll L,ll R){
	if(L==l&&R==r){
		return T[rt];
	}
	ll mid=(l+r)>>1;
	pushdown(rt,l,r);
	if(R<=mid){
		return query(rt<<1,l,mid,L,R);
	}
	else if(L>mid){
		return query(rt<<1|1,mid+1,r,L,R);
	}
	else{
		return query(rt<<1,l,mid,L,mid)+query(rt<<1|1,mid+1,r,mid+1,R);
	}
}

int main(void){
	char s[10];
	ll a,b,c;
	while(scanf("%lld %lld",&n,&q)!=EOF){
		for(ll i=1;i<=n;i++){
			scanf("%lld",&res[i]);
		}
		create(1,1,n);
		memset(add,0,sizeof(add));
		memset(isv,0,sizeof(isv));
		while(q--){
			scanf("%s",s);
			if(s[0]=='Q'){
				scanf("%lld %lld",&a,&b);
				printf("%lld\n",query(1,1,n,a,b));
			}
			else{
				scanf("%lld %lld %lld",&a,&b,&c);
				update(1,1,n,a,b,c);
			}
		}	
	}
	return 0;
}
```

> <span id="jump4">**hdu1698题解**</span>
和前一道题类似，只不过区间更新的形式不再是给区间加上或者减去一个固定的数了，而是把一个区间的数都变成某一个数，所以对于一个固定的区间，上一次的更新对于下一次的更新是没有影响的，在更新的时候$lazy$标记的往下传递的形式就变为了$add[rt<<1]=add[rt],add[rt<<1|1]=add[rt]$。用线段树维护一下区间和然后按照题目要求来更新对应的区间就可以了，复杂度也是$O(nlog_2(n))$
```c++
#include<iostream>
#include<algorithm>
#include<cstring>
#include<string>
#include<cmath>
#include<queue>
#include<stack>
#include<set>
#include<vector>
#include<cstdio>
#include<cstdlib>
#include<map>
#include<deque>
#include<limits.h>
#include<bitset>
#include<ctime>

#define deb(x) cout<<"#---"<<#x<<"=="<<x<<endl

using namespace std;

const long double PI=acos(-1.0); 
const long double eps=1e-6;
const long long maxw=1e17+10;

typedef long long ll;
typedef pair<int,int> pii;
/*head------[@cordercorder]*/

const int maxn=1e5+10;

int T[maxn<<2],add[maxn<<2];
int n,q;
int t;

void create(int rt,int l,int r){
	add[rt]=0;
	if(l==r){
		T[rt]=1;
		return ;
	}
	int mid=(l+r)>>1;
	create(rt<<1,l,mid);
	create(rt<<1|1,mid+1,r);
	T[rt]=T[rt<<1]+T[rt<<1|1];
}

void pushdown(int rt,int l,int r){
	if(add[rt]){
		int mid=(l+r)>>1;
		T[rt<<1]=(mid-l+1)*add[rt];
		T[rt<<1|1]=(r-mid)*add[rt];
		add[rt<<1]=add[rt];
		add[rt<<1|1]=add[rt];
		add[rt]=0;
	}
}

void update(int rt,int l,int r,int L,int R,int val){
	if(l==L&&r==R){
		T[rt]=val*(r-l+1);
		add[rt]=val;
		return ;
	}
	int mid=(l+r)>>1;
	pushdown(rt,l,r);
	if(R<=mid){
		update(rt<<1,l,mid,L,R,val);
	}
	else if(L>mid){
		update(rt<<1|1,mid+1,r,L,R,val);
	}
	else{
		update(rt<<1,l,mid,L,mid,val);
		update(rt<<1|1,mid+1,r,mid+1,R,val);
	}
	T[rt]=T[rt<<1]+T[rt<<1|1];
}

int main(void){
	int x,y;
	int z;
	while(scanf("%d",&t)!=EOF){
		for(int i=1;i<=t;i++){
			scanf("%d %d",&n,&q);
			create(1,1,n);
			while(q--){
				scanf("%d %d %d",&x,&y,&z);
				update(1,1,n,x,y,z);
			}
			printf("Case %d: The total value of the hook is ",i);
			printf("%d.\n",T[1]);
		}
	}
	return 0;
}
```

><span id="jump5">**poj3264题解**</span>
用线段树维护区间最大值和最小值，对于每一个区间询问，输出最大值和最小值的差值即可
```c++
#include<iostream>
#include<algorithm>
#include<cstring>
#include<string>
#include<cmath>
#include<queue>
#include<stack>
#include<set>
#include<vector>
#include<cstdio>
#include<cstdlib>
#include<map>
#include<deque>
#include<limits.h>
#include<bitset>
#include<ctime>

#define deb(x) cout<<"#---"<<#x<<"=="<<x<<endl

using namespace std;

const long double PI=acos(-1.0); 
const long double eps=1e-6;
const long long maxw=1e17+10;

typedef long long ll;
typedef pair<int,int> pii;
/*head------[@cordercorder]*/

const int maxn=5e4+10;

int Max[maxn<<2],Min[maxn<<2];
int a[maxn];

int n,q;

void create(int rt,int l,int r){
	if(l==r){
		Max[rt]=a[l];
		Min[rt]=a[l];
		return ;
	}
	int mid=(l+r)>>1;
	create(rt<<1,l,mid);
	create(rt<<1|1,mid+1,r);
	Max[rt]=max(Max[rt<<1],Max[rt<<1|1]);
	Min[rt]=min(Min[rt<<1],Min[rt<<1|1]);
}

int query_Max(int rt,int l,int r,int L,int R){
	if(L==l&&R==r){
		return Max[rt];
	}
	int mid=(l+r)>>1;
	if(R<=mid){
		return query_Max(rt<<1,l,mid,L,R);
	}
	else if(L>mid){
		return query_Max(rt<<1|1,mid+1,r,L,R);
	}
	else{
		return max(query_Max(rt<<1,l,mid,L,mid),query_Max(rt<<1|1,mid+1,r,mid+1,R));
	}
}

int query_Min(int rt,int l,int r,int L,int R){
	if(L==l&&R==r){
		return Min[rt];
	}
	int mid=(l+r)>>1;
	if(R<=mid){
		return query_Min(rt<<1,l,mid,L,R);
	}
	else if(L>mid){
		return query_Min(rt<<1|1,mid+1,r,L,R);
	}
	else{
		return min(query_Min(rt<<1,l,mid,L,mid),query_Min(rt<<1|1,mid+1,r,mid+1,R));
	}
}

int main(void){
	int A,B;
	scanf("%d %d",&n,&q);
	for(int i=1;i<=n;i++){
		scanf("%d",&a[i]);
	}
	create(1,1,n);
	while(q--){
		scanf("%d %d",&A,&B);
		printf("%d\n",query_Max(1,1,n,A,B)-query_Min(1,1,n,A,B));
	}
	return 0;
}
```

><span id="jump6">**hdu4027题解**</span>
这个题看起来像是用线段树维护区间和然后再区间更新的题，但是由于$\sqrt{a_1}+\sqrt{a_2}+\sqrt{a_3}+\cdots+\sqrt{a_n}\ne\sqrt{a_1+a_2+a_3+\cdots+a_n}$，所以这个题如果我们维护区间和的话不能直接区间更新，而只能一个一个的去单点更新。根据经验，我们知道这样做肯定会$tle$的。但是通过计算，我们可以发现如果向下取整$10^6$只需要经过5次这样的操作就会变成1，故一个很大的数只需要经过几次操作就会变成1，所以开始时直接一个一个的单点更新是没有问题的，但是注意，如果一个区间里面全部是1的话再去更新是没有意义的（$\sqrt{1}=1$），所以当一个区间都是1的时候就不用去更新它了。在单点更新的时候我们可以利用这个性质来剪枝，效果还是比较好的。如果忽略常数的话，这种做法的时间复杂度也是$O(nlog_2(n))$级别的。

```c++
#include<iostream>
#include<algorithm>
#include<cstring>
#include<string>
#include<cmath>
#include<queue>
#include<stack>
#include<set>
#include<vector>
#include<cstdio>
#include<cstdlib>
#include<map>
#include<deque>
#include<limits.h>
#include<bitset>
#include<ctime>

#define deb(x) cout<<"#---"<<#x<<"=="<<x<<endl

using namespace std;

const long double PI=acos(-1.0); 
const long double eps=1e-6;
const long long maxw=1e17+10;

typedef long long ll;
typedef pair<int,int> pii;
/*head------[@cordercorder]*/

const int maxn=1e5+10;

ll T[maxn<<2];
ll add[maxn<<2];
ll n,a[maxn];

void create(ll rt,ll l,ll r){
	add[rt]=0;
	if(l==r){
		T[rt]=a[l];
		return ;
	}
	ll mid=(l+r)>>1;
	create(rt<<1,l,mid);
	create(rt<<1|1,mid+1,r);
	T[rt]=T[rt<<1]+T[rt<<1|1];
}

void update(ll rt,ll l,ll r,ll L,ll R){
	if(l==r){
		T[rt]=sqrt(T[rt]);
		return ;
	}
	if(T[rt]==(r-l+1))
		return;
	ll mid=(l+r)>>1;
	if(R<=mid){
		update(rt<<1,l,mid,L,R);
	}
	else if(L>mid){
		update(rt<<1|1,mid+1,r,L,R);
	}
	else{
		update(rt<<1,l,mid,L,mid);
		update(rt<<1|1,mid+1,r,mid+1,R);
	}
	T[rt]=T[rt<<1]+T[rt<<1|1];
}

ll query(ll rt,ll l,ll r,ll L,ll R){
	if(l==L&&R==r){
		return T[rt];
	}
	ll mid=(l+r)>>1;
	if(R<=mid){
		return query(rt<<1,l,mid,L,R);
	}
	else if(L>mid){
		return query(rt<<1|1,mid+1,r,L,R);
	}
	else{
		return query(rt<<1,l,mid,L,mid)+query(rt<<1|1,mid+1,r,mid+1,R);
	}
}

int main(void){
	ll q;
	ll t,x,y;
	ll sum=0;
	while(scanf("%lld",&n)!=EOF){
		sum++;
		for(ll i=1;i<=n;i++){
			scanf("%lld",&a[i]);
		}
		create(1,1,n);
		scanf("%lld",&q);
		printf("Case #%lld:\n",sum);
		while(q--){
			scanf("%lld %lld %lld",&t,&x,&y);
			if(x>y){
				swap(x,y);
			}
			if(t==0){
				update(1,1,n,x,y);
			}
			else{
				printf("%lld\n",query(1,1,n,x,y));
			}
		}
		printf("\n");
	}
	return 0;
}
```

><span id="jump7">**zoj1610题解**</span>
这个题要求的是区间染色，而我们用线段树维护时维护的是区间内点的颜色，如果按照一般的维护方式会出问题。**比如：如果有三个连续的区间：[1,2],[2,3],[3,4]，我们开始给区间[1,2]染成颜色1（染色后点1的颜色变为颜色1,点2的颜色也变为颜色1）,区间[2,3]染成颜色2（染色后点2的颜色变为颜色2,点3的颜色也变为颜色2），区间[3,4]染成颜色3（染色后点3的颜色变为颜色3,点2的颜色也变为颜色3），然后在给区间[1,2]染成颜色4（染色后点1的颜色变为颜色4,点2的颜色也变为颜色4），那么最后点1的颜色为4，点2的颜色为4，点3的颜色为3，点4的颜色为3，因此最后区间所剩的颜色为4和3。
但是如果我们在纸上画一下，最后的颜色应该为区间[1,2]为颜色4，[2,3]为颜色2，[3,4]为颜色3，最后应该有4,2,3三种颜色，如果用上面的维护方式颜色2就不见了。产生这个问题的原因是相邻的区间之间有交点，更新一段区间时它的相邻区间也会受到影响，所以我们可以把每个区间的左端点$l++$来解决这个问题，**知道了这个再根据题目要求用线段树维护每一个区间的颜色即可。

```c++
#include<iostream>
#include<algorithm>
#include<cstring>
#include<string>
#include<cmath>
#include<queue>
#include<stack>
#include<set>
#include<vector>
#include<cstdio>
#include<cstdlib>
#include<map>
#include<deque>
#include<limits.h>
#include<bitset>
#include<ctime>

#define deb(x) cout<<"#---"<<#x<<"=="<<x<<endl

using namespace std;

const long double PI=acos(-1.0); 
const long double eps=1e-6;
const long long maxw=1e17+10;

typedef long long ll;
typedef pair<int,int> pii;
/*head------[@cordercorder]*/

const int maxn=8e3+10;

int T[maxn<<2];
int add[maxn<<2];
int n;
int res[maxn];
int num[maxn];

void pushdown(int rt){
	if(add[rt]){
		T[rt<<1]=add[rt];
		T[rt<<1|1]=add[rt];
		add[rt<<1]=add[rt];
		add[rt<<1|1]=add[rt];
		add[rt]=0;
	}
}

void update(int rt,int l,int r,int L,int R,int val){
	if(l==L&&R==r){
		T[rt]=val;
		add[rt]=val;
		return ;
	}
	pushdown(rt);
	int mid=(l+r)>>1;
	if(R<=mid){
		update(rt<<1,l,mid,L,R,val);
	}
	else if(L>mid){
		update(rt<<1|1,mid+1,r,L,R,val);
	}
	else{
		update(rt<<1,l,mid,L,mid,val);
		update(rt<<1|1,mid+1,r,mid+1,R,val);
	}
}

void handle(int rt,int l,int r){
	if(l==r){
		res[l]=T[rt];
		return ;
	}
	pushdown(rt);
	int mid=(l+r)>>1;
	handle(rt<<1,l,mid);
	handle(rt<<1|1,mid+1,r);
}

void solve(){
	handle(1,1,8001);
	memset(num,0,sizeof(num));
	for(int i=1;i<=8001;){
		if(res[i]!=0){
			num[res[i]]++;
		}
		int j=i+1;
		while(j<=8001&&res[j]==res[i]){
			j++;
		}
		i=j;
	}
	for(int i=1;i<=8001;i++){
		if(num[i]){
			printf("%d %d\n",i-1,num[i]);
		}
	}
	printf("\n");
}

int main(void){
	int x1,x2,c;
	while(scanf("%d",&n)!=EOF){
		memset(T,0,sizeof(T));
		memset(add,0,sizeof(add));
		memset(res,0,sizeof(res));
		for(int i=1;i<=n;i++){
			scanf("%d %d %d",&x1,&x2,&c);
			++x1;
			++c;
			update(1,1,8001,x1,x2,c);
		}
		solve();
	}
	return 0;
}
```

><span id="jump8">**hdu3974题解**</span>
易知公司中的*leader*、*boss*和*employee*之间的关系可以用有向树来描述，其中*leader*是树根，*boss*是父节点，*employee*是子节点。如果根据题目的要求建树再来模拟的由于数据比较大，肯定会$tle$。所以我们可以先建树，然后跑一遍$dfs$，记录每个节点$dfs$的开始时间和结束时间，利用$dfs$序将数的二维非线性结构转化为一维的线性结构（父节点和子节点的关系用一个区间来表示，父节点的区间包含了其所有子节点的区间），然后用线段树维护这些区间即可。

```c++
#include<iostream>
#include<algorithm>
#include<cstring>
#include<string>
#include<cmath>
#include<queue>
#include<stack>
#include<set>
#include<vector>
#include<cstdio>
#include<cstdlib>
#include<map>
#include<deque>
#include<limits.h>
#include<bitset>
#include<ctime>

#define deb(x) cout<<"#---"<<#x<<"=="<<x<<endl

using namespace std;

const long double PI=acos(-1.0); 
const long double eps=1e-6;
const long long maxw=1e17+10;

typedef long long ll;
typedef pair<int,int> pii;
/*head------[@cordercorder]*/

const int maxn=5e4+10;

int T;
int n,m;
int ss[maxn],ee[maxn];
int cnt;
int t[maxn<<2],add[maxn<<2];

vector<int> p[maxn];
bool isv[maxn];

void handle(int x){
	ss[x]=++cnt;
	for(int i=0;i<p[x].size();i++){
		handle(p[x][i]);
	}
	ee[x]=cnt;
}

void pushdown(int rt){
	if(add[rt]!=-1){
		t[rt<<1]=add[rt];
		t[rt<<1|1]=add[rt];
		add[rt<<1]=add[rt];
		add[rt<<1|1]=add[rt];
		add[rt]=-1;
	}
}

void update(int rt,int l,int r,int L,int R,int val){
	if(l==L&&R==r){
		t[rt]=val;
		add[rt]=val;
		return ;
	}
	pushdown(rt);
	int mid=(l+r)>>1;
	if(R<=mid){
		update(rt<<1,l,mid,L,R,val);
	}
	else if(L>mid){
		update(rt<<1|1,mid+1,r,L,R,val);
	}
	else{
		update(rt<<1,l,mid,L,mid,val);
		update(rt<<1|1,mid+1,r,mid+1,R,val);
	}
}

int query(int rt,int l,int r,int x){
	if(l==r){
		return t[rt];
	}
	pushdown(rt);
	int mid=(l+r)>>1;
	if(x<=mid){
		return query(rt<<1,l,mid,x);
	}
	else{
		return query(rt<<1|1,mid+1,r,x);
	}
}

int main(void){
	int u,v;
	int x,y;
	char str[10];
	while(scanf("%d",&T)!=EOF){
		for(int j=1;j<=T;j++){
			scanf("%d",&n);
			memset(isv,0,sizeof(isv));
			for(int i=1;i<n;i++){
				scanf("%d %d",&u,&v);
				p[v].push_back(u);
				isv[u]=1;
			}
			cnt=0;
			for(int i=1;i<=n;i++){
				if(!isv[i]){
					handle(i);
					break;
				}
			}
			memset(t,-1,sizeof(t));
			memset(add,-1,sizeof(add));
			scanf("%d",&m);
			printf("Case #%d:\n",j);
			while(m--){
				scanf("%s",str);
				if(str[0]=='C'){
					scanf("%d",&x);
					printf("%d\n",query(1,1,cnt,ss[x]));
				}
				else{
					scanf("%d %d",&x,&y);
					update(1,1,cnt,ss[x],ee[x],y);
				}
			}
			for(int i=1;i<=n;i++){
				p[i].clear();
			}
		}
	}
	return 0;
}
```

> <span id="jump9">**hdu4614题解**</span>
当Alice收到了$F$束花时，我们需要求出起始位置$A$到终止位置的空花瓶的数量。如果没有空花瓶，我们就输出***"Can not put any one."***，如果有，我们就从起始位置查找第一个空花瓶，然后再从起始位置开始，查找第一个能够满足可以放满$F$个花瓶的位置，如果从起始位置到终止位置的空花瓶的数量小于$F$，那我们从起始位置开始向花瓶里面放花，一直放到没有空花瓶为止。
**当然，一种比较暴力的做法是一个个枚举右端点，然后找到满足条件的那一个。如果右端点$r$不满足条件，那么比右端点小的$r'$肯定更不满足条件，如果右端点$r$满足条件，那么比右端点大的$r''$肯定也满足条件，因此，我们可以发现满足条件的右端点$r$只有一个，并且肯定是起始位置$A$与终止位置之间的某一个点，所以满足条件的右端点$r$可以通过二分求得**。
然后其它的都是线段树的基本操作：区间修改和区间询问，在这里就不一一赘述了。
```c++
#include<iostream>
#include<algorithm>
#include<cstring>
#include<string>
#include<cmath>
#include<queue>
#include<stack>
#include<set>
#include<vector>
#include<cstdio>
#include<cstdlib>
#include<map>
#include<deque>
#include<limits.h>
#include<bitset>
#include<ctime>

#define deb(x) cout<<"#---"<<#x<<"=="<<x<<endl

using namespace std;

const long double PI=acos(-1.0); 
const long double eps=1e-6;
const long long maxw=1e17+10;

typedef long long ll;
typedef pair<int,int> pii;
/*head------[@cordercorder]*/

const int maxn=5e4+10;

int t;
int n,m;
int sum[maxn<<2],add[maxn<<2];

void create(int rt,int l,int r){
	add[rt]=0;
	if(l==r){
		sum[rt]=1;
		return ;
	}
	int mid=(l+r)>>1;
	create(rt<<1,l,mid);
	create(rt<<1|1,mid+1,r);
	sum[rt]=sum[rt<<1]+sum[rt<<1|1];
}

void pushdown(int rt,int l,int r){
	if(add[rt]==1){
		int mid=(l+r)>>1;
		sum[rt<<1]=(mid-l+1);
		sum[rt<<1|1]=(r-mid);
		add[rt<<1]=add[rt];
		add[rt<<1|1]=add[rt];
		add[rt]=0;
	}
	else if(add[rt]==-1){
		int mid=(l+r)>>1;
		sum[rt<<1]=0;
		sum[rt<<1|1]=0;
		add[rt<<1]=add[rt];
		add[rt<<1|1]=add[rt];
		add[rt]=0;
	}
}

int query(int rt,int l,int r,int L,int R){
	if(l==L&&R==r){
		return sum[rt];
	}
	pushdown(rt,l,r);
	int mid=(l+r)>>1;
	if(R<=mid){
		return query(rt<<1,l,mid,L,R);
	}
	else if(L>mid){
		return query(rt<<1|1,mid+1,r,L,R);
	}
	else{
		return query(rt<<1,l,mid,L,mid)+query(rt<<1|1,mid+1,r,mid+1,R);
	}
}

void update(int rt,int l,int r,int L,int R,bool f){
	if(l==L&&R==r){
		if(f){
			sum[rt]=(r-l+1);
			add[rt]=1;
		}
		else{
			sum[rt]=0;
			add[rt]=-1;
		}
		return ;
	}
	pushdown(rt,l,r);
	int mid=(l+r)>>1;
	if(R<=mid){
		update(rt<<1,l,mid,L,R,f);
	}
	else if(L>mid){
		update(rt<<1|1,mid+1,r,L,R,f);
	}
	else{
		update(rt<<1,l,mid,L,mid,f);
		update(rt<<1|1,mid+1,r,mid+1,R,f);
	}
	sum[rt]=sum[rt<<1]+sum[rt<<1|1];
}

bool check(int st,int ed,int val){
	if(query(1,1,n,st,ed)>=val)
		return 1;
	return 0;
}

int Find(int st,int val){
	int l=st,r=n,mid;
	while(l<r){
		mid=(l+r)>>1;
		if(check(st,mid,val)){
			r=mid;
		}
		else{
			l=mid+1;
		}
	}
	return l;
}

int main(void){
	int k;
	int A,B,F;
	int tmp,pos;
	int L,R;
	scanf("%d",&t);
	while(t--){
		scanf("%d %d",&n,&m);
		create(1,1,n);
		while(m--){
			scanf("%d",&k);
			if(k==1){
				scanf("%d %d",&A,&F);
				++A;
				tmp=query(1,1,n,A,n);
				if(tmp==0){
					puts("Can not put any one.");
					continue;
				}
				if(tmp<F){
					F=tmp;
				}
				L=Find(A,1);
				R=Find(A,F);
				update(1,1,n,L,R,0);
				printf("%d %d\n",--L,--R);
			}
			else{
				scanf("%d %d",&A,&B);
				++A;
				++B;
				tmp=B-A+1-query(1,1,n,A,B);
				printf("%d\n",tmp);
				update(1,1,n,A,B,1);
			}
		}
		printf("\n");
	}
	return 0;
}
```

> <span id="jump10">**hdu3333题解**</span>
这个问题需要计算一段区间内不同数字的和，所以我们用线段树维护区间和，然后考虑线段树的离线做法，先将所有的询问都存起来，然后将所有的询问按照右端点$r$排序，然后从1——n逐个处理每一个$A[i]$，当$i==$(我们询问的右端点时)，我们就可以用线段树求出询问的区间内不同数字的和了。
具体的处理方法是当处理到数$A[i]$时，如果$A[i]$这个数之前没有被处理过，那么我们就把线段树所维护的区间的第$i$个数置为$A[i]$，如果之前这个数被处理过，那么我们就把线段树所维护的区间的这个数上一次出现的位置置为0，再把线段树所维护的区间的第$i$个数置为$A[i]$。我们这样做保证了区间1——$i$所有的数只被计算一次，因为我们的询问是按照右端点$r$排序的，而当一个数在1——$i$出现多次时，我们上面的处理方法相当于只保留与询问的右端点$r$最近的那个数，因此，如果这个数在询问的区间内，是一定能够只被计算一次的，时间复杂度$O((Q+n)*log_2(n))$。
```c++
#include<iostream>
#include<algorithm>
#include<cstring>
#include<string>
#include<cmath>
#include<queue>
#include<stack>
#include<set>
#include<vector>
#include<cstdio>
#include<cstdlib>
#include<map>
#include<deque>
#include<limits.h>
#include<bitset>
#include<ctime>

#define deb(x) cout<<"#---"<<#x<<"=="<<x<<endl

using namespace std;

const long double PI=acos(-1.0); 
const long double eps=1e-6;
const long long maxw=1e17+10;

typedef long long ll;
typedef pair<int,int> pii;
/*head------[@cordercorder]*/

const int maxn=3e4+10;

ll n;
ll a[maxn];
ll q,t;
map<ll,ll> mp;
ll sum[maxn<<2];
ll ans[100005];

struct node{
    ll l;
    ll r;
    ll id;
    bool operator<(const node &a)const{
        return r<a.r;
    }
}Q[100005];

void update(ll rt,ll l,ll r,ll pos,ll val){
    if(l==r){
        sum[rt]=val;
        return ;
    }
    ll mid=(l+r)>>1;
    if(pos<=mid){
        update(rt<<1,l,mid,pos,val);
    }
    else{
        update(rt<<1|1,mid+1,r,pos,val);
    }
    sum[rt]=sum[rt<<1]+sum[rt<<1|1];
}

ll query(ll rt,ll l,ll r,ll L,ll R){
    if(l==L&&R==r){
        return sum[rt];
    }
    ll mid=(l+r)>>1;
    if(R<=mid){
        return query(rt<<1,l,mid,L,R);
    }
    else if(L>mid){
        return query(rt<<1|1,mid+1,r,L,R);
    }
    else{
        return query(rt<<1,l,mid,L,mid)+query(rt<<1|1,mid+1,r,mid+1,R);
    }
}

void solve(){
    sort(Q+1,Q+1+q);
    ll cnt=1;
    memset(sum,0,sizeof(sum));
    for(ll i=1;i<=q;i++){
        while(cnt<=Q[i].r){
            if(mp[a[cnt]]){
                update(1,1,n,mp[a[cnt]],0);
                mp[a[cnt]]=cnt;
                update(1,1,n,cnt,a[cnt]);
            }
            else{
                mp[a[cnt]]=cnt;
                update(1,1,n,cnt,a[cnt]);
            }
            cnt++;
        }
        ans[Q[i].id]=query(1,1,n,Q[i].l,Q[i].r);
        //deb(Q[i].l);
        //deb(Q[i].r);
        //deb(ans[Q[i].id]);
    }
    for(ll i=1;i<=q;i++){
        printf("%lld\n",ans[i]);
    }
    mp.clear();
}

int main(void){
    scanf("%lld",&t);
    while(t--){
        scanf("%lld",&n);
        for(ll i=1;i<=n;i++){
            scanf("%lld",&a[i]);
        }
        scanf("%lld",&q);
        for(ll i=1;i<=q;i++){
            scanf("%lld %lld",&Q[i].l,&Q[i].r);
            Q[i].id=i;
        }
        solve();
    }
    return 0;
}
```

> <span id="jump11">**hdu4630题解**</span>
这道题我们考虑线段树的离线做法，具体方法是将所有的询问按照右端点$r$排序，将每一个数的所有因子都分解出来，如果有的因子出现次数超过两次，那么它一定是这个区间的一个公因子。所以用线段树维护区间的因子，当一个因子出现的次数超过两次时，我们就把这个因子更新在上次出现该因子的位置上。
```c++
#include<iostream>
#include<algorithm>
#include<cstring>
#include<string>
#include<cmath>
#include<queue>
#include<stack>
#include<set>
#include<vector>
#include<cstdio>
#include<cstdlib>
#include<map>
#include<deque>
#include<limits.h>
#include<bitset>
#include<ctime>

#define deb(x) cout<<"#---"<<#x<<"=="<<x<<endl

using namespace std;

typedef long long ll;
typedef pair<int,int> pii;

const int maxn=5e4+10;

int a[maxn];
int t,n;
int Max[maxn<<2];
int Q;
int isv[maxn],ans[maxn];

struct node{
    int l;
    int r;
    int id;
    bool operator<(const node &a)const{
        return r<a.r;
    }
}qur[maxn];

void update(int rt,int l,int r,int pos,int val){
    if(l==r){
        Max[rt]=max(val,Max[rt]);
        return ;
    }
    int mid=(l+r)>>1;
    if(pos<=mid){
        update(rt<<1,l,mid,pos,val);
    }
    else{
        update(rt<<1|1,mid+1,r,pos,val);
    }
    Max[rt]=max(Max[rt<<1],Max[rt<<1|1]);
}

int query(int rt,int l,int r,int L,int R){
    if(l==L&&r==R){
        return Max[rt];
    }
    int mid=(l+r)>>1;
    if(R<=mid){
        return query(rt<<1,l,mid,L,R);
    }
    else if(L>mid){
        return query(rt<<1|1,mid+1,r,L,R);
    }
    else{
        return max(query(rt<<1,l,mid,L,mid),query(rt<<1|1,mid+1,r,mid+1,R));
    }
}

void solve(){
    sort(qur+1,qur+1+Q);
    memset(isv,-1,sizeof(isv));
    memset(Max,0,sizeof(Max));
    int cnt=1;
    for(int i=1;i<=n;i++){
        for(int j=1;j*j<=a[i];j++){
            if(a[i]%j==0){
                if(isv[j]!=-1){
                    update(1,1,n,isv[j],j);
                }
                if(a[i]/j!=j&&isv[a[i]/j]!=-1){
                    update(1,1,n,isv[a[i]/j],a[i]/j);
                }
                isv[j]=i;
                isv[a[i]/j]=i;
            }
        }
        while(cnt<=Q&&qur[cnt].r<=i){
            ans[qur[cnt].id]=query(1,1,n,qur[cnt].l,qur[cnt].r);
            cnt++;
        }
    }
    for(int i=1;i<=Q;i++){
        printf("%d\n",ans[i]);
    }
}

int main(void){
    scanf("%d",&t);
    while(t--){
        scanf("%d",&n);
        for(int i=1;i<=n;i++){
            scanf("%d",&a[i]);
        }
        scanf("%d",&Q);
        for(int i=1;i<=Q;i++){
            scanf("%d %d",&qur[i].l,&qur[i].r);
            qur[i].id=i;
        }
        solve();
    }
    return 0;
}
```

> <span id="jump12">**hdu4325题解**</span>
一个很容易想到的做法就是根据每朵花开放的起始时间和终止时间来建树，对于每朵花开放的时间$[S_i,T_i]$，我们就把将线段树的区间$[S_i,T_i]$置为1，询问的时候我们只需要去单点查询线段树上的叶子节点$T_i$的值就行了，但是由于$S_i,T_i$的范围太大了，达到了$10^9$的级别，根本开不了这么大的数组来建线段树，所以需要离散化。将所有的时间点(包括询问)装入一个数组，从小到大排序，再去重（不去重也可以），然后把时间点在数组内的下标作为新的时间点去建树就行了。
```c++
#include<iostream>
#include<algorithm>
#include<cstring>
#include<string>
#include<cmath>
#include<queue>
#include<stack>
#include<set>
#include<vector>
#include<cstdio>
#include<cstdlib>
#include<map>
#include<deque>
#include<limits.h>
#include<bitset>
#include<ctime>

#define deb(x) cout<<"#---"<<#x<<"=="<<x<<endl

using namespace std;

const long double PI=acos(-1.0); 
const long double eps=1e-6;
const long long maxw=1e17+10;

typedef long long ll;
typedef pair<int,int> pii;
/*head------[@cordercorder]*/

const int maxn=1e5+10;
const int maxn_n=3*maxn;

int t;
int st[maxn],ed[maxn];
int n,m;
int res[maxn_n];
int cnt;
int ask[maxn];
int T[maxn_n<<2],add[maxn_n<<2];

void pushdown(int rt,int l,int r){
    if(add[rt]){
        int mid=(l+r)>>1;
        T[rt<<1]+=(mid-l+1)*add[rt];
        T[rt<<1|1]+=(r-mid)*add[rt];
        add[rt<<1]+=add[rt];
        add[rt<<1|1]+=add[rt];
        add[rt]=0;
    }
}

void update(int rt,int l,int r,int L,int R){
    if(l==L&&R==r){
        T[rt]+=(r-l+1);
        add[rt]+=1;
        return ;
    }
    pushdown(rt,l,r);
    int mid=(l+r)>>1;
    if(R<=mid){
        update(rt<<1,l,mid,L,R);
    }
    else if(L>mid){
        update(rt<<1|1,mid+1,r,L,R);
    }
    else{
        update(rt<<1,l,mid,L,mid);
        update(rt<<1|1,mid+1,r,mid+1,R);
    }
    T[rt]=T[rt<<1]+T[rt<<1|1];
}

int query(int rt,int l,int r,int pos){
    if(l==r){
        return T[rt];
    }
    pushdown(rt,l,r);
    int mid=(l+r)>>1;
    if(pos<=mid){
        return query(rt<<1,l,mid,pos);
    }
    else{
        return query(rt<<1|1,mid+1,r,pos);
    }
}

void solve(){
    memset(T,0,sizeof(T));
    memset(add,0,sizeof(add));
    sort(res+1,res+1+cnt);
    int len=unique(res+1,res+1+cnt)-res-1,tmp;
    int nl,nr;
    for(int i=1;i<=n;i++){
        nl=lower_bound(res+1,res+1+len,st[i])-res;
        nr=lower_bound(res+1,res+1+len,ed[i])-res;
        update(1,1,len,nl,nr);
    }
    int pos;
    for(int i=1;i<=m;i++){
        pos=lower_bound(res+1,res+1+len,ask[i])-res;
        printf("%d\n",query(1,1,len,pos));
    }
}

int main(void){
    scanf("%d",&t);
    for(int k=1;k<=t;k++){
        scanf("%d %d",&n,&m);
        cnt=0;
        for(int i=1;i<=n;i++){
            scanf("%d %d",&st[i],&ed[i]);
            res[++cnt]=st[i];
            res[++cnt]=ed[i];
        }
        for(int i=1;i<=m;i++){
            scanf("%d",&ask[i]);
            res[++cnt]=ask[i];
        }
        printf("Case #%d:\n",k);
        solve();
    }
    return 0;
}
```


  [1]: http://www.buctcoder.com/JudgeOnline/problem.php?id=3414
  [2]: http://hdu.hustoj.com/showproblem.php?pid=1166
  [3]: http://hdu.hustoj.com/showproblem.php?pid=1754
  [4]: http://poj.org/problem?id=3468
  [5]: http://acm.hdu.edu.cn/showproblem.php?pid=1698
  [6]: http://poj.org/problem?id=3264
  [7]: http://acm.hdu.edu.cn/showproblem.php?pid=4027
  [8]: http://acm.zju.edu.cn/onlinejudge/showProblem.do?problemCode=1610
  [9]: http://acm.hdu.edu.cn/showproblem.php?pid=3974
  [10]: http://acm.hdu.edu.cn/showproblem.php?pid=4614
  [11]: http://hdu.hustoj.com/showproblem.php?pid=3333
  [12]: http://hdu.hustoj.com/showproblem.php?pid=4630
  [13]: http://hdu.hustoj.com/showproblem.php?pid=4325