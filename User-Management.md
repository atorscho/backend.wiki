[![User Management](http://i1121.photobucket.com/albums/l510/atorscho/The%20Backend/6ce122b4-5a36-45ff-a4ea-1717432e5a21_zps740df48a.png?t=1420886202)](http://i1121.photobucket.com/albums/l510/atorscho/The%20Backend/UserManagement_zpsff0a0359.png?t=1420886203)

The Backend has a powerful User Management System: you can, besides creating, editing and deleting users, manage groups and their permissions. You can assign specific permissions to the group and them to the users.

### Check access permissions
You can check for group or permission access with these two helper functions: `in()` and `can()`.

##### `in()`
The function accepts one parameter: group handle or group ID.

`var_dump(in('members'));` ==> `true`, if the authenticated user is **in** "Members" group, `false` otherwise.

##### `can()`
The function accepts one parameter: permission handle or permission ID.

`var_dump(can('createUsers'));` ==> `true`, if the authenticated user **can** perform 'createUsers' action, `false` otherwise.

You can also check for access permissions for a specific user:

    $user = User::find(1);

    if (!$user->can('deleteUsers') && !$user->in('admins'))
        return Redirect::back();