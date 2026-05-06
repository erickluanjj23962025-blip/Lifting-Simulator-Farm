local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
   Name = "🏋️ Lifting Fam",
   LoadingTitle = "Carregando...",
   LoadingSubtitle = "Pronto",
   ConfigurationSaving = { Enabled = false }
})

-- // Variáveis de Controle // --
local Flags = {
    Farm = false
}

local Player = game.Players.LocalPlayer

-- // Aba Única // --
local MainTab = Window:CreateTab("Auto Farm", 4483362458)

MainTab:CreateSection("Treino")

-- Botão de Auto Farm (Treinar Sozinho)
MainTab:CreateToggle({
   Name = "Ativar Auto Treino",
   CurrentValue = false,
   Flag = "AutoFarmToggle",
   Callback = function(Value)
      Flags.Farm = Value
      
      task.spawn(function()
          while Flags.Farm do
              local char = Player.Character
              if char then
                  -- Tenta encontrar o peso na mão ou na mochila
                  local tool = char:FindFirstChildOfClass("Tool") or Player.Backpack:FindFirstChildOfClass("Tool")
                  
                  if tool then
                      -- Equipar automaticamente se estiver guardado
                      if tool.Parent ~= char then
                          char.Humanoid:EquipTool(tool)
                      end
                      -- Usar o item
                      tool:Activate()
                  end
              end
              task.wait(0.01) -- Velocidade de clique
          end
      end)
   end,
})

MainTab:CreateSection("Menu")

MainTab:CreateButton({
   Name = "Fechar Menu",
   Callback = function()
      Rayfield:Destroy()
   end,
})
