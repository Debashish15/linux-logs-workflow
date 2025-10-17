### **Scenario :**

1. **Clean log** 
2. **Create a Work Folder** 
3. **Capture output into a file** 
4. **Append New Data** 
5. **Handle Error Separately** 
6. **Use the tee command**

**Task - 1 : Set a workspace and create an empty log** 

1. Logs and start a fresh file 
2. Mkdir command 
3. Directory and The Redirection Operator called greater 
4. Add a sms to the log

```jsx
 > workspace.log
 mkdir workspace
 echo "orkspace created successfully" > workspace.log
 ls -l
```

**Task - 2 : Capture a command output the log** 

1. Current Date
2. Disk Usage the log 
3. Overwrite / add  the date into the log  (>)
4. Append Disk Usage into the log (>>)

```jsx
current date - date 
Disk usage check - df -h

date  
date > workspace.log
df -h
df -h >> workspace.log
```

**Task - 3 : Append More data and handle errors** 

1. Add Running Process  (ps -ef)
2. Capture a error into a separate file 
3. Append Process details 
4. file called errors.log 

```jsx
ps -ef
ps -ef >> workspace.log
command 2> error_file.log
```

**Task - 4 : Pipe Output and save while viewing with tee** 

1. Build a pipeline 
2. Save its output
3. pipe operator 

```jsx
ps -ef | grep root
ps -ef | grep root | tee -a workspace.log
```

**Task - 5: Capture both normal output and errors together** 

1. Single Combined log > Ampersand greater than the Operator 

```jsx
ls / /errors.log &> workspace.log
```

- `>` → stdout only
- `2>` → stderr only
- `&>` → stdout + stderr
- `>>` → append stdout
- `2>>` → append stderr
- `&>>` → append stdout + stderr
