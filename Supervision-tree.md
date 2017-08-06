Supervision tree displays relationship between processes.

# Nodes
There are two types of processes displayed:
 - supervisors - green
 - workers - blue

Links between those are represented by lines drawn between them.

# Exploring the tree

You can traverse this process tree in various different ways.

On the right side you have application list. You can filter applications that are displayed on screen. If you would like to not show information about `IEx` you can just uncheck the tickbox next to the name and then it's supervision tree will dissappear.

[[img/suptree-application.png|width=400px]]

You can also click on the application you want to inspect. It will cause the view to focus on this application and select the root supervior.

# Investigating the details

Once you focus on a PID you can see more details about it.