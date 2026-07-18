# to-do-list 



data = []
def add():
    n = int(input("how many task do you add please tell here :"))
    for i in range(1,n+1):
        a = input("enter your task here :")
        data.append(a)
        print("task add sucessfully...")


def show():
    print("== ALL TASK ==")
    if len(data)== 0:
        print("No task found")
    else:
       for i in range(len(data)):
           print(f"{i+1} : {data[i]}")

def update():
    show()
    n = int(input("which task do you update :"))
    c = input("enter new name of your task :")
    found = False
    for i  in range(len(data)):
        if  n == i+1:
            data[i] = c
            print("update task sucessfully..")
            found = True
            break
    if not found :
        print("task not found")


def search():
    s = input("enter task name for seaarching your task :")
    found = False
    for i in range(len(data)):
        if s == data[i]:
            print(f"{i+1} : {data[i]}")
            found  = True
    if not found:
        print("no such as task exist")
        
            


dumb_data = []

def delete():
    show()

    choice = int(input("which task do you delete :")) - 1
    found = False
    for i in range(len(data)):
        if choice == i:
            dumb_data.append(data[i])
            data.pop(i)
            print("task deleted sucessfully...")
            found = True
            break
    if not found:
        print("task not found")


def history():
    print("== DELETED TASK ==")
    if len(dumb_data) == 0:
        print("no deleted task")
    else:
      for i in range(len(dumb_data)):
          print(f"{i+1} : {dumb_data[i]}")


while True:
    print("== PYTHON TO-DO LIST ==")
    print("1 add task")
    print("2 show all task")
    print("3 delete  task")
    print("4 show deleted task ")
    print("5 update task")
    print("6 search task")
    print("7 exit")

    c = input("enter your response :")

    if c == '1':
        add()
    elif  c == "2":
        show()
    elif c == "3":
        delete()
    elif c =="4":
        history()
    elif  c =="5":
        update()
    elif c == '6':
        search()
    elif c == '7':
        print("programe end ")
        break
       
       
