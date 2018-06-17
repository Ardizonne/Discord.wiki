# c
import discord

TOKEN = 'NDU0ODE4ODkzMTU3MTA1Njc0.Df4SwA.grV7SqpbSYBLpjjf7J8A2sv-cTc'

client = discord.Client()

@client.event
async def on_message(message):
    # we do not want the bot to reply to itself
    if message.author == client.user:
        return





@client.event
async def on_ready():
    print('Logged in as')
    print(client.user.name)
    print(client.user.id)
    print('------')

client.run(TOKEN)