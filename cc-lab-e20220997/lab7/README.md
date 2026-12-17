# Cloud Lab 7 Submission — API Gateway and DynamoDB

Copy this template to `cc-lab-YOUR_ID/lab7/README.md` in your own repository. Follow [the instructions](lab7-instruction.md). Put your screenshots in `lab7/images/` and your three scripts in `lab7/`.

- **Student name:HONG Dyhengmesa**
- **Student ID:e20220997**
- **Learner Lab user name:voclabs/user5619585=HONG_DYHENGMESA**
- **Date completed:**

---

## 1. DynamoDB table

![Fruits table](images/01-dynamodb-table.png)

## 2. Table items

![Items in the Fruits table](images/02-dynamodb-items.png)

## 3. REST API resources

![API resources and methods](images/03-api-resources.png)

## 4. GET mapping template

![GET mapping template](images/04-get-mapping-template.png)

## 5. POST /fruit

![POST request](images/05-post-request.png)

## 6. GET /fruit/{name}

![GET request](images/06-get-request.png)

## 7. Stage and Invoke URL

![Stage v1](images/07-stage.png)

## Scripts

- [populate_table.py](populate_table.py)
- [get_fruit.py](get_fruit.py)
- [add_fruit.py](add_fruit.py)

---

## Questions

1. `Apple / Red` and `Apple / Green` are two separate items. Why does DynamoDB accept two items with the same `Name`?
    The Fruits table uses a composite primary key made up of both the partition key (Name) and the sort key (Color). DynamoDB only requires the combination of both keys to be unique. Because Apple / Red and Apple / Green have different Color values, their composite keys are unique and DynamoDB stores them as two separate items.
2. Your API's `GET` method sends a `POST` request to DynamoDB. Explain why.
    DynamoDB's API expects every action (including GetItem) to be sent as an HTTP POST request containing a JSON payload in the request body (specifying TableName and Key). Since a client's GET request does not use a JSON body, API Gateway translates the incoming GET request into a POST request to DynamoDB's GetItem action.
3. What does a mapping template do? Use your GET template as the example: where does each value come from?
    A mapping template transforms the incoming request data into the exact JSON format that the backend service (DynamoDB) requires. In the GET template:
    "TableName": "Fruits" is a static value specifying the target table.
    "$input.params('name')" extracts the fruit name from the URL path parameter (/fruit/{name}).
    "$input.params('color')" extracts the color from the URL query string parameter (?color=...).
4. What happened when you called `GET /fruit/Apple` **without** the `color` parameter? Why?
   The request fails (returns an error or an empty {} response instead of the item). Because Fruits has a composite primary key, DynamoDB's GetItem requires both Name and Color to look up an exact item—without color, the Color key is missing/empty (and color was also marked as a Required query parameter in the Method Request).
5. This API has no server and no Lambda function. Name one advantage and one limit of integrating API Gateway directly with DynamoDB.
   Advantage: Lower latency, lower cost, and less maintenance—there are no servers to manage, no Lambda functions to write, and no Lambda cold starts or invocation charges.
    Limit: Very limited business logic—Velocity Template Language (VTL) mapping templates are difficult to debug and cannot handle complex operations like multi-table workflows, external API calls, or custom data processing.

## Problems and how I solved them (optional)

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

## Clean up

- [x] `FruitsAPI` deleted.
- [x] `Fruits` table deleted.