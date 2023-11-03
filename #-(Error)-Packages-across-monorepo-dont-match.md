# Troubleshooting

Handling mismatched package versions
As your monorepo grows, you may end up with different versions of packages in different workspaces.

For instance, app may use react@18.0.0, but web may use react@17.0.0. This is especially true when you've just [migrated from a multi-repo setup](https://turbo.build/repo/docs/handbook/migrating-to-a-monorepo).

Mis-matched dependencies in different repositories can mean that code runs unexpectedly. React, for instance, will error if there is more than one version installed.

@manypkg/cli
Our recommended method for handling this problem is with @manypkg/cli - a CLI which can ensure that your dependencies match across your repositories.

### First, install @manypkg/cli in your root package.json:

json
Copy code
{
  "dependencies": {
    "@manypkg/cli": "latest"
  }
}
Add a postinstall script in your root package.json to check and ensure that your dependencies match across repositories:

json
Copy code
{
  "scripts": {
    "postinstall": "manypkg check"
  }
}
Additionally, you can run manypkg fix to automatically update and ensure matching dependencies throughout your repository.

shell
Copy code
$ npx manypkg fix
This setup will help you maintain consistent package versions across different workspaces in your monorepo.