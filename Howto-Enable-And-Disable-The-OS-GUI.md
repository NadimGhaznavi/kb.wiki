# Print the current default:
```
systemctl get-default
```

# Set a new default:
```
systemctl set-default <new-default>
```
-where *<new-default>* is:

|Default           | Description         |
|------------------|---------------------|
|multi-user.target | Console interface   |
|graphical.target  | Graphical interface |