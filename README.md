# leetcode
杨辉三角形
vector<int> getRow(int rowIdex){
    vector<vector<int>> row(rowIdex,vector<int>(2,1));
    vector<int> res={1};
    int sum;
    if (rowIdex==0){
        return res;
    }
    for (size_t i = 1; i < rowIdex; i++){
        for (size_t j = 0; j < i; j++){
            sum=row[i-1][j]+row[i-1][j+1];
            row[i].insert(row[i].begin()+j+1,sum);
        }
    }
    return row[rowIdex-1];
}
