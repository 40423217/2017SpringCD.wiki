Part1. 閱讀關於Onshape的Design paper，並且寫出心得：

Part2.寫出篩選學生數量的.py檔：

    移除學生姓名
    data = open ("./2b0503.txt", encoding="utf-8").read()
    count = 0

    student = data.split("\n")[2:]
    for i in range(len(student)):
        each = student[i].split("\t")
        if each[1] !="出席":
        count = =count + 1
    print(len(student), count)

    保留學生姓名
    data = open ("./2b0503-1.txt", encoding="utf-8").read()
    count = 0

    student = data.split("\n")[2:]
    for i in range(len(student)):
        each = student[i].split("\t")
        if each[2] !="出席":
            count = =count + 1
    print(len(student), count)

  補充：

    移除學生姓名較好處理：

    1. 因為中文增加處理程序，占用處理空間：

       中文一個字站 16 位元。

    2. 數字或英文開頭處理程序較簡易且快速：

       數字一個字 1 位元，英文一個字母 8 位元。

    3.嘗試利用Cango做出正齒輪

Part3.第二組fossil：

    https://mde2a2.kmol.info/cdbg2/index