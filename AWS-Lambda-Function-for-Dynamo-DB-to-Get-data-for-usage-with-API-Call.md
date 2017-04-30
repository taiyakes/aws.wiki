`# This Lambda function get date from api and display in json format all the result of the queries.`

`import boto3`

`import json`

`import decimal`

`from boto3.dynamodb.conditions import Key, Attr`

`from botocore.exceptions import ClientError`

`print('Loading function')`

`class DecimalEncoder(json.JSONEncoder):`

    `def default(self, o):`

        `if isinstance(o, decimal.Decimal):`

            `if o % 1 > 0:`

                `return float(o)`

            `else:`

                `return int(o)`

        `return super(DecimalEncoder, self).default(o)`
        
`def lambda_handler(event, context):`
    
    
    
    `dynamodb = boto3.resource('dynamodb')  `
    `table = dynamodb.Table('myfueldata')`
    `mydate = str(event['fordate'])`
    `response = table.get_item(`
        `Key={`
            `'date': mydate ,`
            `}`
        `)`
    `item = response['Item']`
    `#outputresult = json.dumps(item, indent=4, cls=DecimalEncoder)`
    `outputresult = item`
    `return outputresult`
