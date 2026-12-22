# Dijkstra

虽然有人说它不是贪心，但是更多人说它是。那它就是贪心。
> 算法维护两个集合：
>
> 已确定集合 S：距离已经最终确定的节点
>
> 未确定集合 T：距离还可能被更新的节点
>
> 每轮从 T 中选 dist 最小的节点 u，把它加入 S，并用 u 的所有出边去松弛 T 中的邻居。
>
> 因为所有边权 w≥0，所以"从源点出发经过 T 中任何节点再到 u"的路径，长度一定 ≥ 直接到 u 的当前距离。也就是说，不可能存在一条绕经其他未确定节点的路径使其值更短。
```cpp
#include <algorithm>
#include <iostream>
#include <vector>
#include <queue>
#define int long long
using namespace std;
const int INF = (1LL << 62);

struct Edge
{
	int to;
	int w;
};

signed main()
{
	int n, m, s;
	cin >> n >> m >> s;
	vector <vector<Edge>> g(n + 1);
	for (int i = 0; i < m; i++)
	{
		int u, v, w;
		cin >> u >> v >> w;
		g[u].push_back({ v ,w });
	}

	vector <int> dist(n + 1, INF);
	priority_queue <pair <int, int>, vector <pair <int, int>>, greater <pair <int, int>>> pq;


	dist[s] = 0;
	pq.push({0 ,s});

	while (!pq.empty())
	{
		auto [d ,u] = pq.top();
		pq.pop();
		if (dist[u] < d)
			continue;
		for (auto e : g[u])
		{
			int v = e.to;
			int w = e.w;
			
			if (dist[u] + w < dist[v])
			{
				dist[v] = dist[u] + w;
				pq.push({ dist[v] ,v });
			}
		}
	}

	for (int i = 1; i <= n; i++)
		cout << dist[i] << " ";
	cout << endl;
	return 0;
}
```
