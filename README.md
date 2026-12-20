#include <iostream>
#include <string>
#include <ctime>
#include <iomanip>
using namespace std;

// ---------------- Personalized parameters ----------------
const int RR = 55;
const int T_DIGIT = RR / 10;              // 5
const int U_DIGIT = RR % 10;              // 5
const int M = 11 + (RR % 5);              // hash table size = 11
const int START_V = RR % 7;               // 6
const int DEST_V = (RR + 3) % 7;          // 2
const int MAXM = 15;

// ---------------- Banner ----------------
void printBanner() {
    time_t now = time(0);
    tm *lt = localtime(&now);
    char dateBuf[20], timeBuf[20];
    strftime(dateBuf, sizeof(dateBuf), "%d-%m-%Y", lt);
    strftime(timeBuf, sizeof(timeBuf), "%H:%M:%S", lt);
    cout << "\n=========================================================\n";
    cout << "DATA STRUCTURES AND ALGORITHMS\n";
    cout << "ASSIGNMENT 4\n";
    cout << "Student Name : Urooj Fatima\n";
    cout << "Roll Number  : F24-0655\n";
    cout << "Date         : " << dateBuf << "\n";
    cout << "Time         : " << timeBuf << "\n";
    cout << "=========================================================\n";
}

// ---------------- Data (change these to your own hometown data) ----------------
const int NKEYS = 10;
const string KEYS[NKEYS] = {
    "Home of Urooj Fatima", "POF Wah Cantt", "Wah Medical College",
    "Wah Cantt Railway Station", "Hasan Abdal Panja Sahib", "Faisal Mosque Islamabad",
    "Islamabad International Airport", "Centaurus Mall Islamabad", "Daman-e-Koh Islamabad",
    "Rawalpindi Railway Station"
};
const string SEARCH_EXISTING = "Centaurus Mall Islamabad";
const string SEARCH_MISSING = "Wah Cantt Cinema";
const string DELETE_KEY = "Rawalpindi Railway Station";

int asciiSum(const string &s) {
    int sum = 0;
    for (size_t i = 0; i < s.size(); i++) sum += (unsigned char)s[i];
    return sum;
}

int hashKey(const string &s) {
    return (asciiSum(s) + RR) % M;
}

// =========================================================
// PART 1B: Hash table using separate chaining
// =========================================================
struct CNode {
    string key;
    CNode *next;
};

class ChainTable {
    CNode *table[MAXM];
    int collisions;
    int count;
public:
    ChainTable() : collisions(0), count(0) {
        for (int i = 0; i < M; i++) table[i] = NULL;
    }
    ~ChainTable() {
        for (int i = 0; i < M; i++) {
            CNode *p = table[i];
            while (p) { CNode *t = p; p = p->next; delete t; }
        }
    }

    void insert(const string &key) {
        int sum = asciiSum(key);
        int h = (sum + RR) % M;
        cout << "Insert \"" << key << "\"  sum = " << sum << ", h = (" << sum << " + " << RR
             << ") mod " << M << " = " << h;
        CNode *n = new CNode;
        n->key = key;
        n->next = NULL;
        if (table[h] == NULL) {
            table[h] = n;
            cout << "  -> placed in empty bucket\n";
        } else {
            collisions++;
            cout << "  -> COLLISION (bucket already has \"" << table[h]->key << "\"), added to chain\n";
            CNode *p = table[h];
            while (p->next) p = p->next;
            p->next = n;
        }
        count++;
    }

    void display() const {
        for (int i = 0; i < M; i++) {
            cout << "[" << setw(2) << i << "] ";
            if (table[i] == NULL) { cout << "(empty)\n"; continue; }
            for (CNode *p = table[i]; p; p = p->next) cout << p->key << " -> ";
            cout << "NULL\n";
        }
    }

    int getCollisions() const { return collisions; }

    void printLoadFactor() const {
        cout << "Load Factor = " << count << " / " << M << " = "
             << fixed << setprecision(3) << (double)count / M << "\n";
    }

    void search(const string &key) const {
        int h = hashKey(key);
        int comps = 0;
        cout << "Search \"" << key << "\" -> bucket " << h << "\n";
        for (CNode *p = table[h]; p; p = p->next) {
            comps++;
            if (p->key == key) {
                cout << "  FOUND in bucket " << h << " (comparisons: " << comps << ")\n";
                return;
            }
        }
        cout << "  NOT FOUND (comparisons: " << comps << ")\n";
    }

    void remove(const string &key) {
        int h = hashKey(key);
        CNode *p = table[h], *prev = NULL;
        while (p && p->key != key) { prev = p; p = p->next; }
        if (!p) { cout << "Key not found, nothing deleted.\n"; return; }
        if (prev) prev->next = p->next; else table[h] = p->next;
        delete p;
        count--;
        cout << "Deleted \"" << key << "\" from bucket " << h << "\n";
    }
};

void part1B() {
    cout << "\n===== PART 1B: HASH TABLE USING CHAINING =====\n";
    cout << "Hash table size m = 11 + (" << RR << " mod 5) = " << M << "\n";
    cout << "h(key) = (ASCII sum + " << RR << ") mod " << M << "\n\n";
    ChainTable t;
    for (int i = 0; i < NKEYS; i++) t.insert(KEYS[i]);
    cout << "\n--- Complete hash table (chaining) ---\n";
    t.display();
    cout << "\nTotal collisions (chaining): " << t.getCollisions() << "\n";
    t.printLoadFactor();
    cout << "\n--- Search existing key ---\n";
    t.search(SEARCH_EXISTING);
    cout << "--- Search missing key ---\n";
    t.search(SEARCH_MISSING);
    cout << "\n--- Delete existing key ---\n";
    t.remove(DELETE_KEY);
    t.display();
    t.printLoadFactor();
}

// =========================================================
// PART 1C: Hash table using linear probing
// =========================================================
void part1C() {
    cout << "\n===== PART 1C: HASH TABLE USING LINEAR PROBING =====\n";
    cout << "Table size m = " << M << ", h(key) = (ASCII sum + " << RR << ") mod " << M << "\n\n";
    string table[MAXM];
    bool used[MAXM];
    int home[MAXM];
    for (int i = 0; i < M; i++) { used[i] = false; home[i] = -1; }
    int collisions = 0, stored = 0;

    for (int i = 0; i < NKEYS; i++) {
        int h = hashKey(KEYS[i]);
        cout << "Insert \"" << KEYS[i] << "\"  home index = " << h << "\n";
        int idx = h, tries = 0;
        while (used[idx] && tries < M) {
            cout << "   COLLISION: position " << idx << " occupied by \"" << table[idx] << "\", probe next\n";
            collisions++;
            idx = (idx + 1) % M;
            tries++;
        }
        if (tries == M) { cout << "   TABLE FULL\n"; continue; }
        table[idx] = KEYS[i];
        used[idx] = true;
        home[idx] = h;
        stored++;
        cout << "   -> stored at position " << idx << "\n";
    }

    cout << "\n--- Complete hash table (linear probing) ---\n";
    for (int i = 0; i < M; i++) {
        cout << "[" << setw(2) << i << "] ";
        if (!used[i]) cout << "(empty)\n";
        else cout << table[i] << "   (home index " << home[i] << ")\n";
    }
    cout << "\nTotal collisions (linear probing): " << collisions << "\n";
    cout << "Load factor = " << stored << " / " << M << " = " << fixed << setprecision(3)
         << (double)stored / M << "\n\n";

    string searchKeys[2] = {SEARCH_EXISTING, SEARCH_MISSING};
    for (int s = 0; s < 2; s++) {
        int idx = hashKey(searchKeys[s]), probes = 0, foundAt = -1;
        while (used[idx] && probes < M) {
            probes++;
            if (table[idx] == searchKeys[s]) { foundAt = idx; break; }
            idx = (idx + 1) % M;
        }
        cout << "Search \"" << searchKeys[s] << "\": ";
        if (foundAt >= 0) cout << "FOUND at position " << foundAt << " (probes: " << probes << ")\n";
        else cout << "NOT FOUND (probes: " << probes << ")\n";
    }
}

// =========================================================
// PART 2: Binary Search Tree
// =========================================================
struct BNode {
    int key;
    BNode *left, *right;
};

BNode *newNode(int k) {
    BNode *n = new BNode;
    n->key = k; n->left = n->right = NULL;
    return n;
}

BNode *insertBST(BNode *root, int k) {
    if (!root) return newNode(k);
    if (k < root->key) root->left = insertBST(root->left, k);
    else root->right = insertBST(root->right, k);
    return root;
}

bool searchBST(BNode *root, int k) {
    while (root) {
        if (k == root->key) return true;
        root = (k < root->key) ? root->left : root->right;
    }
    return false;
}

BNode *minNode(BNode *r) { while (r->left) r = r->left; return r; }
BNode *maxNode(BNode *r) { while (r->right) r = r->right; return r; }

BNode *deleteBST(BNode *root, int k) {
    if (!root) return NULL;
    if (k < root->key) root->left = deleteBST(root->left, k);
    else if (k > root->key) root->right = deleteBST(root->right, k);
    else {
        if (!root->left) { BNode *t = root->right; delete root; return t; }
        if (!root->right) { BNode *t = root->left; delete root; return t; }
        BNode *s = minNode(root->right);          // inorder successor
        root->key = s->key;
        root->right = deleteBST(root->right, s->key);
    }
    return root;
}

void inorder(BNode *r) { if (r) { inorder(r->left); cout << r->key << " "; inorder(r->right); } }
void preorder(BNode *r) { if (r) { cout << r->key << " "; preorder(r->left); preorder(r->right); } }
void postorder(BNode *r) { if (r) { postorder(r->left); postorder(r->right); cout << r->key << " "; } }

int heightEdges(BNode *r) {
    if (!r) return -1;
    int l = heightEdges(r->left), rr = heightEdges(r->right);
    return 1 + (l > rr ? l : rr);
}

void printSideways(BNode *r, int level) {
    if (!r) return;
    printSideways(r->right, level + 1);
    for (int i = 0; i < level; i++) cout << "      ";
    cout << r->key << "\n";
    printSideways(r->left, level + 1);
}

void freeTree(BNode *r) { if (r) { freeTree(r->left); freeTree(r->right); delete r; } }

void part2() {
    cout << "\n===== PART 2: BINARY SEARCH TREE =====\n";
    cout << "key_i = (" << RR << " + 13 x i) mod 100\n";
    int keys[10];
    for (int i = 0; i < 10; i++) {
        keys[i] = (RR + 13 * i) % 100;
        cout << "key_" << i << " = " << keys[i] << "\n";
    }
    BNode *root = NULL;
    for (int i = 0; i < 10; i++) root = insertBST(root, keys[i]);
    cout << "\nInserted in order i = 0..9.\n";

    cout << "\n--- BST structure (sideways: right on top, root at left) ---\n";
    printSideways(root, 0);

    cout << "\nInorder   : "; inorder(root); cout << "\n";
    cout << "Preorder  : "; preorder(root); cout << "\n";
    cout << "Postorder : "; postorder(root); cout << "\n";
    cout << "\nHeight (edges) = " << heightEdges(root) << "\n";
    cout << "Smallest key = " << minNode(root)->key << "\n";
    cout << "Largest key  = " << maxNode(root)->key << "\n";

    cout << "\nSearch key_5 = " << keys[5] << " : " << (searchBST(root, keys[5]) ? "FOUND" : "NOT FOUND") << "\n";

    cout << "\n--- Delete root key_0 = " << keys[0] << " (inorder successor used) ---\n";
    root = deleteBST(root, keys[0]);
    cout << "\nUpdated BST structure:\n";
    printSideways(root, 0);
    cout << "\nInorder after deletion: "; inorder(root); cout << "\n";
    cout << "New root = " << root->key << ", new height = " << heightEdges(root) << "\n";
    freeTree(root);
}

// =========================================================
// PART 3: Graph, BFS and DFS
// =========================================================
const int V = 7;
const string LOC[V] = {
    "POF Wah Cantt", "Wah Medical College", "Wah Cantt Railway Station",
    "Hasan Abdal Panja Sahib", "Faisal Mosque Islamabad", "Islamabad International Airport",
    "Centaurus Mall Islamabad"
};

struct Edge { int to; double w; };
Edge adj[V][V];
int deg[V];
int totalRoads = 0;

void addRoad(int a, int b, double w) {
    adj[a][deg[a]].to = b; adj[a][deg[a]].w = w; deg[a]++;
    adj[b][deg[b]].to = a; adj[b][deg[b]].w = w; deg[b]++;
    totalRoads++;
}

void sortAdjByName() {
    for (int v = 0; v < V; v++) {
        for (int i = 1; i < deg[v]; i++) {
            Edge key = adj[v][i];
            int j = i - 1;
            while (j >= 0 && LOC[adj[v][j].to] > LOC[key.to]) { adj[v][j + 1] = adj[v][j]; j--; }
            adj[v][j + 1] = key;
        }
    }
}

void buildGraph() {
    for (int i = 0; i < V; i++) deg[i] = 0;
    totalRoads = 0;
    // Distances in km (replace with your own Google Maps driving distances)
    addRoad(0, 1, 4.5);
    addRoad(0, 2, 3.2);
    addRoad(1, 2, 2.8);
    addRoad(0, 3, 14.8);
    addRoad(2, 3, 13.9);
    addRoad(3, 5, 38.5);
    addRoad(0, 4, 43.2);
    addRoad(1, 4, 44.0);
    addRoad(4, 6, 9.1);
    addRoad(4, 5, 29.7);
    addRoad(5, 6, 33.4);
    sortAdjByName();
}

void showGraph() {
    cout << "\n--- Vertices ---\n";
    for (int i = 0; i < V; i++) cout << "Vertex " << i << " : " << LOC[i] << "\n";
    cout << "\n--- Adjacency list (with distances) ---\n";
    for (int v = 0; v < V; v++) {
        cout << v << " (" << LOC[v] << ")\n";
        for (int i = 0; i < deg[v]; i++)
            cout << "     -> " << adj[v][i].to << " (" << LOC[adj[v][i].to] << ", "
                 << fixed << setprecision(1) << adj[v][i].w << " km)\n";
    }
    cout << "Total roads: " << totalRoads << "\n";
}

void bfs(int start) {
    bool vis[V] = {false};
    int q[V], head = 0, tail = 0;
    vis[start] = true; q[tail++] = start;
    cout << "BFS order: ";
    bool first = true;
    while (head < tail) {
        int u = q[head++];
        if (!first) cout << "  ->  ";
        cout << u << " (" << LOC[u] << ")";
        first = false;
        for (int i = 0; i < deg[u]; i++) {
            int w = adj[u][i].to;
            if (!vis[w]) { vis[w] = true; q[tail++] = w; }
        }
    }
    cout << "\n";
}

void dfsRec(int u, bool vis[], bool &first) {
    vis[u] = true;
    if (!first) cout << "  ->  ";
    cout << u << " (" << LOC[u] << ")";
    first = false;
    for (int i = 0; i < deg[u]; i++) {
        int w = adj[u][i].to;
        if (!vis[w]) dfsRec(w, vis, first);
    }
}

void dfs(int start) {
    bool vis[V] = {false};
    bool first = true;
    cout << "DFS order: ";
    dfsRec(start, vis, first);
    cout << "\n";
}

void part3() {
    cout << "\n===== PART 3: GRAPH, BFS AND DFS =====\n";
    cout << "Travel mode for distances: Driving (Google Maps)\n";
    buildGraph();
    showGraph();
    cout << "\nStarting vertex = " << RR << " mod 7 = " << START_V << " (" << LOC[START_V] << ")\n";
    cout << "Neighbours are visited in alphabetical order of location names.\n\n";
    bfs(START_V);
    cout << "\n";
    dfs(START_V);
}

// =========================================================
// PART 4: Dijkstra with own binary min-heap
// =========================================================
class MinHeap {
    double d[100];
    int v[100];
    int n;
    bool before(int i, int j) const {
        if (d[i] != d[j]) return d[i] < d[j];
        return v[i] < v[j];
    }
    void swp(int i, int j) {
        double td = d[i]; d[i] = d[j]; d[j] = td;
        int tv = v[i]; v[i] = v[j]; v[j] = tv;
    }
public:
    MinHeap() : n(0) {}
    bool empty() const { return n == 0; }
    void insert(double dist, int vert) {
        d[n] = dist; v[n] = vert;
        int i = n++;
        while (i > 0 && before(i, (i - 1) / 2)) { swp(i, (i - 1) / 2); i = (i - 1) / 2; }
    }
    void extractMin(double &dist, int &vert) {
        dist = d[0]; vert = v[0];
        n--;
        if (n > 0) {
            d[0] = d[n]; v[0] = v[n];
            int i = 0;
            while (true) {
                int l = 2 * i + 1, r = 2 * i + 2, m = i;
                if (l < n && before(l, m)) m = l;
                if (r < n && before(r, m)) m = r;
                if (m == i) break;
                swp(i, m); i = m;
            }
        }
    }
    void display() const {
        cout << "   Heap array: [";
        for (int i = 0; i < n; i++) {
            cout << "(" << fixed << setprecision(1) << d[i] << ", v" << v[i] << ")";
            if (i + 1 < n) cout << ", ";
        }
        cout << "]\n";
    }
};

void part4() {
    cout << "\n===== PART 4: DIJKSTRA WITH OWN MIN-HEAP =====\n";
    buildGraph();
    cout << "Start = " << START_V << " (" << LOC[START_V] << "), Destination = "
         << DEST_V << " (" << LOC[DEST_V] << ")\n";

    const double INF = 1e9;
    double dist[V];
    int prev[V];
    for (int i = 0; i < V; i++) { dist[i] = INF; prev[i] = -1; }
    dist[START_V] = 0.0;

    MinHeap h;
    int ops = 0;
    cout << "\n--- Heap state after each of the first five heap operations ---\n";
    h.insert(0.0, START_V);
    ops++;
    cout << "Operation " << ops << ": insert(0.0, v" << START_V << ")\n"; h.display();

    while (!h.empty()) {
        double du; int u;
        h.extractMin(du, u);
        ops++;
        if (ops <= 5) {
            cout << "Operation " << ops << ": extractMin() -> (" << fixed << setprecision(1) << du << ", v" << u << ")\n";
            h.display();
        }
        if (du > dist[u]) continue;                // lazy deletion
        for (int i = 0; i < deg[u]; i++) {
            int w = adj[u][i].to;
            double nd = dist[u] + adj[u][i].w;
            if (nd < dist[w]) {
                dist[w] = nd; prev[w] = u;
                h.insert(nd, w);
                ops++;
                if (ops <= 5) {
                    cout << "Operation " << ops << ": insert(" << fixed << setprecision(1) << nd << ", v" << w << ")\n";
                    h.display();
                }
            }
        }
    }

    cout << "\n--- Shortest distance from " << LOC[START_V] << " ---\n";
    for (int i = 0; i < V; i++)
        cout << "To " << i << " (" << LOC[i] << "): " << fixed << setprecision(1) << dist[i] << " km\n";

    cout << "\nShortest path to destination " << DEST_V << " (" << LOC[DEST_V] << "):\n";
    int path[V], len = 0;
    for (int x = DEST_V; x != -1; x = prev[x]) path[len++] = x;
    for (int i = len - 1; i >= 0; i--) {
        cout << path[i] << " (" << LOC[path[i]] << ")";
        if (i > 0) cout << "  ->  ";
    }
    cout << "\nTotal distance = " << fixed << setprecision(1) << dist[DEST_V] << " km\n";
}

// =========================================================
// PART 5: Topological sort (Kahn) and cycle detection
// =========================================================
const int C = 6;
const string COURSE[C] = {"Programming Fundamentals", "Object-Oriented Programming", "Data Structures",
                          "Algorithms", "Database Systems", "Software Engineering"};
bool dep[C][C];

void runKahn() {
    int indeg[C] = {0};
    for (int a = 0; a < C; a++)
        for (int b = 0; b < C; b++)
            if (dep[a][b]) indeg[b]++;
    cout << "Indegrees: ";
    for (int i = 0; i < C; i++) cout << i << ":" << indeg[i] << "  ";
    cout << "\n";

    int q[C], head = 0, tail = 0;
    cout << "Vertices with indegree 0:";
    for (int i = 0; i < C; i++) if (indeg[i] == 0) { q[tail++] = i; cout << " " << i; }
    cout << "\n";

    int order[C], processed = 0;
    while (head < tail) {
        int u = q[head++];
        order[processed++] = u;
        cout << "  Process " << u << " (" << COURSE[u] << ")";
        for (int b = 0; b < C; b++) {
            if (dep[u][b]) {
                indeg[b]--;
                if (indeg[b] == 0) { q[tail++] = b; cout << "  [" << b << " now has indegree 0]"; }
            }
        }
        cout << "\n";
    }
    cout << "Processed " << processed << " of " << C << " vertices.\n";
    if (processed == C) {
        cout << "Valid topological order: ";
        for (int i = 0; i < C; i++) {
            cout << order[i] << " (" << COURSE[order[i]] << ")";
            if (i + 1 < C) cout << "  ->  ";
        }
        cout << "\n";
    } else {
        cout << "RESULT: CYCLE DETECTED. No valid topological ordering exists.\n";
    }
}

void part5() {
    cout << "\n===== PART 5: TOPOLOGICAL SORT AND CYCLE DETECTION =====\n";
    for (int a = 0; a < C; a++) for (int b = 0; b < C; b++) dep[a][b] = false;
    dep[0][1] = dep[0][2] = true;
    dep[1][2] = dep[1][5] = true;
    dep[2][3] = dep[2][4] = true;
    dep[3][5] = true;
    dep[4][5] = true;

    cout << "\n--- Courses ---\n";
    for (int i = 0; i < C; i++) cout << i << " : " << COURSE[i] << "\n";
    cout << "\n--- Dependencies (A -> B means A before B) ---\n";
    for (int a = 0; a < C; a++)
        for (int b = 0; b < C; b++)
            if (dep[a][b]) cout << COURSE[a] << " -> " << COURSE[b] << "\n";

    cout << "\n--- Kahn's algorithm on the original graph ---\n";
    runKahn();

    cout << "\n--- Cycle test: existing edge Data Structures -> Algorithms (2 -> 3) ---\n";
    cout << "Adding reverse edge Algorithms -> Data Structures (3 -> 2)\n";
    dep[3][2] = true;
    cout << "\n--- Kahn's algorithm again ---\n";
    runKahn();
}

void showParameters() {
    cout << "\n===== PERSONALIZED PARAMETERS =====\n";
    cout << "RR = " << RR << ", T = " << T_DIGIT << ", U = " << U_DIGIT << "\n";
    cout << "Hash table size m = 11 + (RR mod 5) = " << M << "\n";
    cout << "Hash function: h(key) = (ASCII sum of key + " << RR << ") mod " << M << "\n";
    cout << "Graph starting vertex = RR mod 7 = " << START_V << "\n";
    cout << "Graph destination vertex = (RR + 3) mod 7 = " << DEST_V << "\n";
    cout << "BST keys: key_i = (" << RR << " + 13 x i) mod 100, i = 0..9\n";
}

// ---------------- Main menu ----------------
int main() {
    int choice = -1;
    do {
        printBanner();
        cout << "WAH CANTT AND ISLAMABAD INFORMATION AND NAVIGATION SYSTEM\n";
        cout << "1. Part 1B: Hash Table - Chaining\n";
        cout << "2. Part 1C: Hash Table - Linear Probing\n";
        cout << "3. Part 2 : Binary Search Tree\n";
        cout << "4. Part 3 : Graph, BFS and DFS\n";
        cout << "5. Part 4 : Dijkstra with Min-Heap\n";
        cout << "6. Part 5 : Topological Sort and Cycle Detection\n";
        cout << "7. Show personalized parameters\n";
        cout << "0. Exit\n";
        cout << "Enter choice: ";
        if (!(cin >> choice)) break;
        switch (choice) {
            case 1: part1B(); break;
            case 2: part1C(); break;
            case 3: part2(); break;
            case 4: part3(); break;
            case 5: part4(); break;
            case 6: part5(); break;
            case 7: showParameters(); break;
            case 0: cout << "Goodbye!\n"; break;
            default: cout << "Invalid choice.\n";
        }
    } while (choice != 0);
    return 0;
}
