# Discord-bot
# Discord-bot
import discord
from discord.ext import commands
import os
from keep_alive import keep_alive

intents = discord.Intents.default()
intents.message_content = True
bot = commands.Bot(command_prefix='!', intents=intents)

@bot.event
async def on_ready():
    print(f'Bot đã online: {bot.user}')

@bot.command()
async def ping(ctx):
    await ctx.send('Pong! Bot đang chạy 24/24')

keep_alive()
bot.run(os.environ['TOKEN'])
