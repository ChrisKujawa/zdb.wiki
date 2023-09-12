# Advanced zdb usage

This section describes some advanced zdb usages.

## Find the highest process model version

```sh
zdb process list -p snapshot/ > processes.json # get all process model meta data
cat processes.json | jq '.[] | select( .bpmnProcessId == "PROCESS_ID" ).version' | sort -n | tail -1 # sort and tail to find the highest version
```


## Read the process model from a create deployment command

Generally, you can [inspect deployed processes](https://github.com/Zelldon/zdb#inspect-processes), but when a Deployment was rejected the process will not be available in the state. If you want to find it, you'll need to read it from the rejected create deployment command.

```sh
zdb log print -p=/tmp/data/raft-partition/partitions/1/ \
  | jq '. | select(.valueType == "DEPLOYMENT") | select(.intent == "CREATE") | .value.resources[].resource' \
  | cut -c 2- | rev| cut -c 2- | rev \
  | base64 -D \
  | pbcopy
```

1. print the records from the log `zdb log print -p=<path>`
   (or print a specific record if you know the position `zdb log search --position=<position> -p=<path>`)
2. filter for the DEPLOYMENT:CREATE record and retrieve its resource:
`jq '. | select(.valueType == "DEPLOYMENT") | select(.intent == "CREATE") | .value.resources[].resource'`
3. cut off the `"` from the json string: `cut -c 2- | rev| cut -c 2- | rev`
4. decode the base64 resource: `base64 -D`
5. copy to clipboard: `pbcopy`

If your resource is a BPMN model, you'll now have an XML representation of it. You can paste this into the XML tab of a new BPMN diagram in Camunda Modeler.