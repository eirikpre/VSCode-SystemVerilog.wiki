1. Edit the version number in package.json
```javascript
"version": "<new_release_number>",
```
2. Go to [https://github.com/eirikpre/VSCode-SystemVerilog/releases](https://github.com/eirikpre/VSCode-SystemVerilog/releases) and click 'Draft New Release'
3. Click 'Choose a tag' and type in a new tag name and click 'Create new tag'
4. Click 'Generate release notes'
5. Copy the generated release notes and reformat them to fit into CHANGELOG.md
6. Commit the changes to master
7. Go to [https://github.com/eirikpre/VSCode-SystemVerilog/releases](https://github.com/eirikpre/VSCode-SystemVerilog/releases) (i.e. refersh the page you had open earlier) and click 'Draft New Release'. Type in a version starting with letter 'v': `v0.major.minor` and click 'Create new tag'
8. Click 'Generate release notes'
9. Click 'Publish Release'
10. Go to the [Actions page](https://github.com/eirikpre/VSCode-SystemVerilog/actions) and ensure the actions to publish the release run and pass.
